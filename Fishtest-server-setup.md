1. Make a clean install of CentOS 7.x or Ubuntu 16.04-17.10 (virtual machine, cloud instance etc.)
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

# create user fishtest
useradd -m fishtest
usermod -aG wheel fishtest

# install epel repo
yum install -y epel-release
yum update -y

# install required packages
yum install -y zsh git gcc

# install mongodb community edition
cat << EOF > /etc/yum.repos.d/mongodb-org-3.6.repo
[mongodb-org-3.6]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/\$releasever/mongodb-org/3.6/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-3.6.asc
EOF

sudo yum install -y mongodb-org

# install python
yum install -y python python-devel python-pip python-zmq numpy scipy

pip install --upgrade pip setuptools wheel
pip install pyramid
pip install waitress
pip install boto
pip install requests

# download and prepare fishtest
sudo -i -u fishtest << EOF
git clone https://github.com/glinscott/fishtest.git
touch fishtest.secret
touch fishtest.captcha.secret
EOF

# pull some PRs: mandatory for an up to date installation
# comment out if a PR will be committed upstream
# https://github.com/glinscott/fishtest/pull/43
# https://github.com/glinscott/fishtest/pull/106
sudo -i -u fishtest << EOF
cd fishtest
git config --global user.email "you@example.com"
git config --global user.name "Your Name"
git pull --no-edit origin pull/43/head
git pull --no-edit origin pull/106/head
EOF

# setup fishtest
sudo -i -u fishtest << EOF
cd /home/fishtest/fishtest/fishtest
python setup.py develop --user
EOF

# install fishtest as systemd service
cat << EOF > /etc/systemd/system/fishtest.service
[Unit]
Description=Fishtest Server: connect to port 6543
After=network.target mongod.service

[Service]
Type=forking
ExecStart=/home/fishtest/fishtest/fishtest/start.sh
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
After=network.target mongod.service

[Service]
Type=simple
ExecStart=/home/fishtest/fishtest/fishtest/start_dev.sh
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
sudo -i -u fishtest python << EOF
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
firewall-cmd --permanent --zone=public --add-service=http
firewall-cmd --permanent --zone=public --add-port=6542/tcp
firewall-cmd --permanent --zone=public --add-forward-port=port=80:proto=tcp:toport=6543
firewall-cmd --reload
systemctl enable firewalld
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
*/5 * * * * ~/fishtest/fishtest/utils/scavenge.py

# Update the users table
*/29 * * * * ~/fishtest/fishtest/utils/update_users.py

EOF0
) | crontab -
EOF

# add some bash variables

sudo -i -u fishtest << EOF
cat << EOF0 >> .bashrc
export FISHTEST_IP=127.0.0.1
export AWS_ACCESS_KEY_ID=
export AWS_SECRET_ACCESS_KEY=

source /etc/bash_completion.d/git
EOF0
EOF
```

#### Ubuntu 16.40-17.10 setup script
```bash
#!/bin/bash
# to setup a fishtest server on Ubuntu, simply run: 
# sudo -H bash setup-fishtest.sh 2>&1 | tee setup-fishtest.sh.log
#
# to use fishtest open a browser and connect to:
# http://<ip-address>

# create user fishtest
useradd -m fishtest
usermod -aG sudo fishtest

# install required packages
apt update
apt install -y zsh git

# install mongodb community edition
apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2930ADAE8CAF5059EE73BB4B58712A2291FA4AD5
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.6 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.6.list
apt update
sudo apt install -y mongodb-org

# install python
apt install -y python python-dev python-pip python-numpy python-scipy python-zmq

pip install --upgrade pip setuptools wheel
pip install pyramid
pip install waitress
pip install boto
pip install requests

# download and prepare fishtest
sudo -i -u fishtest << EOF
git clone https://github.com/glinscott/fishtest.git
touch fishtest.secret
touch fishtest.captcha.secret
EOF

# pull some PRs: mandatory for an up to date installation
# comment out if a PR will be committed upstream
# https://github.com/glinscott/fishtest/pull/43
# https://github.com/glinscott/fishtest/pull/106
sudo -i -u fishtest << EOF
cd fishtest
git config --global user.email "you@example.com"
git config --global user.name "Your Name"
git pull --no-edit origin pull/43/head
git pull --no-edit origin pull/106/head
EOF

# setup fishtest
sudo -i -u fishtest << EOF
cd /home/fishtest/fishtest/fishtest
python setup.py develop --user
EOF

# install fishtest as systemd service
cat << EOF > /etc/systemd/system/fishtest.service
[Unit]
Description=Fishtest Server: connect to port 6543
After=network.target mongodb.service

[Service]
Type=forking
ExecStart=/home/fishtest/fishtest/fishtest/start.sh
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
After=network.target mongodb.service

[Service]
Type=simple
ExecStart=/home/fishtest/fishtest/fishtest/start_dev.sh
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
sudo -i -u fishtest python << EOF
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

# install e configure firewalld redirecting the port 80 to the port 6543
apt purge -y ufw
apt install -y firewalld

systemctl start firewalld
firewall-cmd --permanent --zone=public --add-service=http
firewall-cmd --permanent --zone=public --add-port=6542/tcp
firewall-cmd --permanent --zone=public --add-forward-port=port=80:proto=tcp:toport=6543
firewall-cmd --reload
systemctl enable firewalld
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
*/5 * * * * ~/fishtest/fishtest/utils/scavenge.py

# Update the users table
*/29 * * * * ~/fishtest/fishtest/utils/update_users.py

EOF0
) | crontab -
EOF

# add some bash variables
sudo -i -u fishtest << EOF
cat << EOF0 >> .bashrc
export FISHTEST_IP=127.0.0.1
export AWS_ACCESS_KEY_ID=
export AWS_SECRET_ACCESS_KEY=
EOF0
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
git clone https://github.com/glinscott/fishtest.git

cd fishtest
git config --global user.email "you@example.com"
git config --global user.name "Your Name"

# add here the upstream branch to be tested
#git remote add <your_upstream> https://github.com/<your_username>/fishtest
#git pull --no-edit <your_upstream> <your_branch>
# add here the PR to be tested
#git pull --no-edit origin pull/<PR_number>/head

# pull some mandatory PRs for an up to date installation
# delete a pull if the PR will be committed upstream
# https://github.com/glinscott/fishtest/pull/43
# https://github.com/glinscott/fishtest/pull/106
git pull --no-edit origin pull/43/head
git pull --no-edit origin pull/106/head

# setup fishtest
cd /home/fishtest/fishtest/fishtest
python setup.py develop --user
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