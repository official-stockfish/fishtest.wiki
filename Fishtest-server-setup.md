1. Make a clean install of CentOS 7.x or Ubuntu 18.04 (virtual machine, cloud instance etc.)
2. Write the script *setup-fishtest.sh*, use the script below for your Linux distribution
3. Run the setup script using sudo
  ```
  sudo -H bash setup-fishtest.sh 2>&1 | tee setup-fishtest.sh.log
  ```
4. Open a web browser using the ip_address of the fishtest server (http://ip_address/login) and create some tests with these users:
  * user00 (with password user00), to approve test
  * user01 (with password user01), to create test
5. Connect a worker using the ip_address of the fishtest server, to have multiple workers make some copies of *worker* folder.
  ```
  python worker.py --host <ip_address> --concurrency <n_cores> <username> <password>
  ```
6. To debug the server with the Pyramid Debug Toolbar, login on Ubuntu, use the following commands to start/stop the `fishtest_dbg.service`, and open a browser using the port 6542 (http://ip_address:6542).
  ```
  # start the debug session
  sudo systemctl start fishtest_dbg.service
  
  # stop the debug session
  sudo systemctl stop fishtest_dbg.service
  ```

#### CentOS 7.x setup script
```bash
#!/bin/bash
# to setup a fishtest server on CentOS, simply run: 
# sudo -H bash setup-fishtest.sh 2>&1 | tee setup-fishtest.sh.log
#
# to use fishtest open a browser and connect to:
# http://<ip-address>

# set the password
usrpwd='<your_password>'

# create user fishtest
useradd -m -s /bin/bash fishtest
echo fishtest:$usrpwd | chpasswd
usermod -aG wheel fishtest
sudo -i -u fishtest << EOF
mkdir .ssh
chmod 700 .ssh
touch .ssh/authorized_keys
chmod 600 .ssh/authorized_keys
EOF

# add some bash variables
sudo -i -u fishtest << EOF
cat << EOF0 >> .bashrc
export FISHTEST_IP=127.0.0.1
export AWS_ACCESS_KEY_ID=
export AWS_SECRET_ACCESS_KEY=
export VENV=/home/fishtest/fishtest/fishtest/env
source /etc/bash_completion.d/git
source scl_source enable python27
EOF0
EOF

# update
yum update -y

# install git
yum install -y git

# install software collections python
yum install -y centos-release-scl
yum install -y python27

# install mongodb community edition
cat << EOF > /etc/yum.repos.d/mongodb-org-4.0.repo
[mongodb-org-4.0]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/\$releasever/mongodb-org/4.0/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-4.0.asc
EOF

yum install -y mongodb-org

# download and prepare fishtest
sudo -i -u fishtest << EOF
git clone --single-branch --branch master https://github.com/glinscott/fishtest.git
echo '' > fishtest.secret
echo '' > fishtest.captcha.secret

cat << EOF0 > .netrc
# GitHub authentication to raise API rate limit
machine api.github.com
login 
password 
EOF0
chmod 400 .netrc
EOF

# pull some PRs: mandatory for an up to date installation
# comment out if a PR will be committed upstream
# https://github.com/glinscott/fishtest/pull/43
sudo -i -u fishtest << EOF
cd fishtest
git config user.email "you@example.com"
git config user.name "Your Name"
git pull --no-edit origin pull/43/head
EOF

# setup fishtest in a virtual environment
sudo -i -u fishtest << EOF
virtualenv \$VENV
\$VENV/bin/pip install --upgrade pip setuptools wheel
cd /home/fishtest/fishtest/fishtest
\$VENV/bin/pip install -e .
EOF

# install fishtest as systemd service
cat << EOF > /etc/systemd/system/fishtest.service
[Unit]
Description=Fishtest Server: connect to port 6543
After=multi-user.target mongod.service

[Service]
Type=simple
ExecStart=/usr/bin/scl enable python27 -- /home/fishtest/fishtest/fishtest/env/bin/pserve production.ini
Restart=on-failure
RestartSec=3
User=fishtest
WorkingDirectory=/home/fishtest/fishtest/fishtest

[Install]
WantedBy=multi-user.target
EOF

# install also fishtest debug as systemd service
cat << EOF > /etc/systemd/system/fishtest_dbg.service
[Unit]
Description=Fishtest Server Debug: connect to port 6542
After=multi-user.target mongod.service

[Service]
Type=simple
ExecStart=/usr/bin/scl enable python27 -- /home/fishtest/fishtest/fishtest/env/bin/pserve development.ini --reload
User=fishtest
WorkingDirectory=/home/fishtest/fishtest/fishtest

[Install]
WantedBy=multi-user.target
EOF

# enable the autostart for fishtest.service
# check the log with: sudo journalctl -u fishtest.service
systemctl daemon-reload
systemctl enable fishtest.service

# start fishtest server
systemctl start mongod.service
systemctl start fishtest.service

# add some default users:
# "user00" (with password "user00"), as approver
# "user01" (with password "user01"), as normal user
sudo -i -u fishtest \$VENV/bin/python << EOF
import os, sys
sys.path.append(os.path.expanduser('~/fishtest/fishtest/fishtest'))
from rundb import RunDb
rdb = RunDb()
rdb.userdb.create_user('user00', 'user00', 'user00@user00.user00')
rdb.userdb.add_user_group('user00', 'group:approvers')
user = rdb.userdb.get_user('user00')
user['blocked'] = False
rdb.userdb.users.save(user)
rdb.userdb.create_user('user01', 'user01','user01@user01.user01')
user = rdb.userdb.get_user('user01')
user['blocked'] = False
rdb.userdb.users.save(user)
EOF

# configure firewalld redirecting the port 80 to the port 6543
systemctl start firewalld
systemctl enable firewalld
firewall-cmd --permanent --zone=public --add-service=http
firewall-cmd --permanent --zone=public --add-service=https
firewall-cmd --permanent --zone=public --add-port=6542/tcp
firewall-cmd --permanent --zone=public --add-forward-port=port=80:proto=tcp:toport=6543
firewall-cmd --reload
firewall-cmd --list-all

# write cron jobs
(crontab -l ; cat << EOF
# Restart server every six hours
20 */6 * * * systemctl restart fishtest.service

EOF
) | crontab -

sudo -i -u fishtest << EOF
(crontab -l ; cat << EOF0
# Backup mongodb database every hour and upload to s3
# keep disabled on dev server
# 2 * * * * ~/fishtest/fishtest/utils/backup.sh

# Remove clients that are not updating any more
*/5 * * * * /usr/bin/scl enable python27 -- ~/fishtest/fishtest/env/bin/python ~/fishtest/fishtest/utils/scavenge.py

# Update the users table
*/29 * * * * /usr/bin/scl enable python27 -- ~/fishtest/fishtest/env/bin/python ~/fishtest/fishtest/utils/update_users.py

# Purge old pgn files
36 4 * * * /usr/bin/scl enable python27 -- ~/fishtest/fishtest/env/bin/python ~/fishtest/fishtest/utils/purge_pgn.py

EOF0
) | crontab -
EOF
```

#### Ubuntu 18.04 setup script
```bash
#!/bin/bash
# to setup a fishtest server on Ubuntu, simply run: 
# sudo -H bash setup-fishtest.sh 2>&1 | tee setup-fishtest.sh.log
#
# to use fishtest open a browser and connect to:
# http://<ip-address>

# set the password
usrpwd='<your_password>'

# create user fishtest
useradd -m -s /bin/bash fishtest
echo fishtest:$usrpwd | chpasswd
usermod -aG sudo fishtest
sudo -i -u fishtest << EOF
mkdir .ssh
chmod 700 .ssh
touch .ssh/authorized_keys
chmod 600 .ssh/authorized_keys
EOF

# add some bash variables
sudo -i -u fishtest << EOF
cat << EOF0 >> .profile

export FISHTEST_IP=127.0.0.1
export AWS_ACCESS_KEY_ID=
export AWS_SECRET_ACCESS_KEY=
export VENV=/home/fishtest/fishtest/fishtest/env
EOF0
EOF

# install required packages
apt update && apt full-upgrade -y && apt autoremove -y && apt clean
apt install -y git

# install python
apt install -y python-minimal python-pip
pip install virtualenv

# install mongodb community edition
wget -qO - https://www.mongodb.org/static/pgp/server-4.0.asc | sudo apt-key add -
echo "deb [ arch=amd64 ] https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/4.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.0.list
apt update
apt install -y mongodb-org

# download and prepare fishtest
sudo -i -u fishtest << EOF
git clone --single-branch --branch master https://github.com/glinscott/fishtest.git
echo '' > fishtest.secret
echo '' > fishtest.captcha.secret

cat << EOF0 > .netrc
# GitHub authentication to raise API rate limit
machine api.github.com
login 
password 
EOF0
chmod 400 .netrc
EOF

# pull some PRs: mandatory for an up to date installation
# comment out if a PR will be committed upstream
# https://github.com/glinscott/fishtest/pull/43
sudo -i -u fishtest << EOF
cd fishtest
git config user.email "you@example.com"
git config user.name "Your Name"
git pull --no-edit origin pull/43/head
EOF

# setup fishtest
sudo -i -u fishtest << EOF
virtualenv \$VENV
\$VENV/bin/pip install --upgrade pip setuptools wheel
cd /home/fishtest/fishtest/fishtest
\$VENV/bin/pip install -e .
EOF

# install fishtest as systemd service
cat << EOF > /etc/systemd/system/fishtest.service
[Unit]
Description=Fishtest Server: connect to port 6543
After=multi-user.target mongodb.service

[Service]
Type=simple
ExecStart=/home/fishtest/fishtest/fishtest/env/bin/pserve production.ini
Restart=on-failure
RestartSec=3
User=fishtest
WorkingDirectory=/home/fishtest/fishtest/fishtest

[Install]
WantedBy=multi-user.target
EOF

# install also fishtest debug as systemd service
cat << EOF > /etc/systemd/system/fishtest_dbg.service
[Unit]
Description=Fishtest Server Debug: connect to port 6542
After=multi-user.target mongodb.service

[Service]
Type=simple
ExecStart=/home/fishtest/fishtest/fishtest/env/bin/pserve development.ini --reload
User=fishtest
WorkingDirectory=/home/fishtest/fishtest/fishtest

[Install]
WantedBy=multi-user.target
EOF

# enable the autostart for mongod.service and fishtest.service
# check the log with: sudo journalctl -u fishtest.service
systemctl daemon-reload
systemctl enable mongod.service
systemctl enable fishtest.service

# start fishtest server
systemctl start mongod.service
systemctl start fishtest.service

# add some default users:
# "user00" (with password "user00"), as approver
# "user01" (with password "user01"), as normal user
sudo -i -u fishtest \$VENV/bin/python << EOF
import os, sys
sys.path.append(os.path.expanduser('~/fishtest/fishtest/fishtest'))
from rundb import RunDb
rdb = RunDb()
rdb.userdb.create_user('user00', 'user00', 'user00@user00.user00')
rdb.userdb.add_user_group('user00', 'group:approvers')
user = rdb.userdb.get_user('user00')
user['blocked'] = False
rdb.userdb.users.save(user)
rdb.userdb.create_user('user01', 'user01','user01@user01.user01')
user = rdb.userdb.get_user('user01')
user['blocked'] = False
rdb.userdb.users.save(user)
EOF

# install and configure firewalld redirecting the port 80 to the port 6543
apt purge -y ufw
apt install -y firewalld

systemctl start firewalld
systemctl enable firewalld
firewall-cmd --permanent --zone=public --add-service=http
firewall-cmd --permanent --zone=public --add-service=https
firewall-cmd --permanent --zone=public --add-port=22222/tcp
firewall-cmd --permanent --zone=public --add-port=6542/tcp
firewall-cmd --permanent --zone=public --add-forward-port=port=80:proto=tcp:toport=6543
firewall-cmd --reload
firewall-cmd --list-all

# write cron jobs
(crontab -l ; cat << EOF
# Restart server every six hours
20 */6 * * * systemctl restart fishtest.service

EOF
) | crontab -

sudo -i -u fishtest << EOF
(crontab -l ; cat << EOF0
# Backup mongodb database every hour and upload to s3
# keep disabled on dev server
# 2 * * * * ~/fishtest/fishtest/utils/backup.sh

# Remove clients that are not updating any more
*/5 * * * * ~/fishtest/fishtest/env/bin/python ~/fishtest/fishtest/utils/scavenge.py

# Update the users table
*/29 * * * * ~/fishtest/fishtest/env/bin/python ~/fishtest/fishtest/utils/update_users.py

# Purge old pgn files
36 4 * * *  ~/fishtest/fishtest/env/bin/python ~/fishtest/fishtest/utils/purge_pgn.py

EOF0
) | crontab -
EOF
```

## Update the fishtest server to test a PR/branch
Use this script to update the fishtest server to test a PR/branch

```bash
#!/bin/bash
# to update a fishtest server simply run:
# sudo -H bash update-fishtest.sh 2>&1 | tee update-fishtest.sh.log
#
# to use fishtest open a browser and connect to:
# http://<ip-address>

STAMP=$(date +%Y%m%d%H%M%S --utc -d '1 hour')

systemctl stop fishtest

# download and prepare fishtest
sudo -i -u fishtest << EOF
tar -czvf fishtest.$STAMP.tgz fishtest
rm -rf fishtest
git clone --single-branch --branch master https://github.com/glinscott/fishtest.git

cd fishtest
git config user.email "you@example.com"
git config user.name "Your Name"

# add here the upstream branch to be tested
#git remote add <your_upstream> https://github.com/<your_username>/fishtest
#git pull --no-edit <your_upstream> <your_branch>
# add here the PR to be tested
#git pull --no-edit origin pull/<PR_number>/head

# pull some mandatory PRs for an up to date installation
# delete a pull if the PR will be committed upstream
# https://github.com/glinscott/fishtest/pull/43
git pull --no-edit origin pull/43/head

# setup fishtest
virtualenv \$VENV
\$VENV/bin/pip install --upgrade pip setuptools wheel
cd /home/fishtest/fishtest/fishtest
\$VENV/bin/pip install -e .
EOF

echo "repo sync finished, start the server with:"
echo "sudo systemctl start fishtest"
```

## Backup and restore fishtest mongodb
Use the mongodb tools in a temporary folder, e.g.
* backup: `mongodump && tar -czvf dump.tgz dump && rm -rf dump`
* restore: `tar -xzvf dump.tgz && mongorestore --drop && rm -rf dump`

----------------------------

## FAQ (server maintenance, etc.) ##

#### How to react if there is a bad worker? ####

Sometime a badly configured worker client may post lots of losses on time during tests, or cause some tests to stop. The best policy to follow in these cases would be:

1. open a thread in the fishcooking forum, reporting about the worker anomalous behavior.
2. write an email to the user asking to control the worker and to write some info in the fishcooking thread.
3. in case of failure of previous steps: block the user.

#### How to block a malicious user? ####

Approvers (and only approvers) can now block malicious users on fishtest:

1. login with your own approver username/password
2. click on a run to see the test page
3. all the workers names are now a hyperlink for the approvers
4. click on a worker name (field "username")
5. you view some info about the user: e.g. the email
6. you can block/unblock the user. If blocked the user cannot login in fishtest (e.g. submitting a test) and the workers cannot join the framework