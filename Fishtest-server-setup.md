1. Use a clean install Ubuntu 18.04 (virtual machine, cloud instance etc.)
2. Copy the script *setup-fishtest.sh*:
   1. writing your password in the variable `usrpwd`
   2. (optional to use https) writing your fully qualified domain name in the variable `hostname` 
3. Run the setup script with:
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
6. Stop, start the fishtest services with:
  ```
  # start the services
  sudo systemctl start fishtest@{6543..6546}.service
  
  # stop the services
  sudo systemctl stop fishtest@{6543..6546}.service
  ```
7. To debug the server with the Pyramid Debug Toolbar, login on Ubuntu, use the following commands to start/stop the `fishtest_dbg.service`, and open a browser using the port 6542 (http://ip_address:6542).
  ```
  # start the debug session
  sudo systemctl start fishtest_dbg.service
  
  # stop the debug session
  sudo systemctl stop fishtest_dbg.service
  ```

#### setup script for Ubuntu 18.04
```bash
#!/bin/bash
# to setup a fishtest server on Ubuntu 18.04, simply run: 
# sudo -H bash setup-fishtest.sh 2>&1 | tee setup-fishtest.sh.log
#
# to use fishtest connect a browser to:
# http://<ip-address> or http://<fully_qualified_domain_name>

usrpwd='<your_password>'

servername=$(hostname --all-ip-addresses)
# use a fully qualified domain names (http/https)
# servername='<fully_qualified_domain_name>'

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

export FISHTEST_HOST=127.0.0.1
export AWS_ACCESS_KEY_ID=
export AWS_SECRET_ACCESS_KEY=
export VENV=/home/fishtest/fishtest/fishtest/env
EOF0
EOF

# set secrets
sudo -i -u fishtest << EOF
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

# install required packages
apt update && apt full-upgrade -y && apt autoremove -y && apt clean
apt install -y ufw git nginx

# configure ufw
ufw allow ssh
ufw allow http
ufw allow https
ufw allow 6542
ufw --force enable
ufw status verbose

# configure nginx
cat << EOF > /etc/nginx/sites-available/fishtest.conf
upstream backend_runs {
    server 127.0.0.1:6543;
}

upstream backend_tests {
    server 127.0.0.1:6544;
}

upstream backend_lb {
    server 127.0.0.1:6545;
    server 127.0.0.1:6546;
}

server {
    listen 80;
    listen [::]:80;

    server_name  $servername;

    location / {
        proxy_pass http://backend_lb;

        proxy_set_header X-Forwarded-Proto \$scheme;
        proxy_set_header X-Forwarded-For \$proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Host \$host:\$server_port;
        proxy_set_header X-Forwarded-Port \$server_port;

        client_max_body_size    10m;
        client_body_buffer_size 128k;
        proxy_connect_timeout   60s;
        proxy_send_timeout      90s;
        proxy_read_timeout      90s;
        proxy_buffering         off;
        proxy_temp_file_write_size 64k;
        proxy_redirect          off;

        location /api/active_runs {
            proxy_pass http://backend_lb;
        }

        location /api/download_pgn {
            proxy_pass http://backend_lb;
        }

        location /api/download_pgn_100 {
            proxy_pass http://backend_lb;
        }

        location /api/request_version {
            proxy_pass http://backend_lb;
        }

        location /api/upload_pgn {
            proxy_pass http://backend_lb;
        }

        location /api/ {
            proxy_pass http://backend_runs;
        }

        location /tests/user/ {
            proxy_pass http://backend_lb;
        }

        location /tests/ {
            proxy_pass http://backend_runs;
        }

        location /tests {
            proxy_pass http://backend_tests;
        }
    }
}
EOF

unlink /etc/nginx/sites-enabled/default
ln -sf /etc/nginx/sites-available/fishtest.conf /etc/nginx/sites-enabled/fishtest.conf
systemctl enable nginx.service
systemctl restart nginx.service

# install python
apt install -y python-minimal python-pip
pip install virtualenv

# install mongodb community edition
wget -qO - https://www.mongodb.org/static/pgp/server-4.0.asc | sudo apt-key add -
echo "deb [ arch=amd64 ] https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/4.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.0.list
apt update
apt install -y mongodb-org

# download fishtest
sudo -i -u fishtest << EOF
git clone --single-branch --branch master https://github.com/glinscott/fishtest.git
EOF

# pull some PRs: mandatory for an up to date installation
# comment out if a PR will be committed upstream
# https://github.com/glinscott/fishtest/pull/43
# https://github.com/glinscott/fishtest/pull/383
# https://github.com/glinscott/fishtest/pull/394
sudo -i -u fishtest << EOF
cd fishtest
git config user.email "you@example.com"
git config user.name "Your Name"
git pull --no-edit origin pull/43/head
git pull --no-edit origin pull/383/head
git pull --no-edit origin pull/394/head
EOF

# setup fishtest
sudo -i -u fishtest << 'EOF'
virtualenv $VENV
$VENV/bin/pip install --upgrade pip setuptools wheel
cd /home/fishtest/fishtest/fishtest
$VENV/bin/pip install -e .
EOF

# install fishtest as systemd service
cat << EOF > /etc/systemd/system/fishtest@.service
[Unit]
Description=Fishtest Server port %i
After=multi-user.target mongodb.service

[Service]
Type=simple
ExecStart=/home/fishtest/fishtest/fishtest/env/bin/pserve production.ini http_port=%i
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
Description=Fishtest Server Debug port 6542
After=multi-user.target mongodb.service

[Service]
Type=simple
ExecStart=/home/fishtest/fishtest/fishtest/env/bin/pserve development.ini --reload
User=fishtest
WorkingDirectory=/home/fishtest/fishtest/fishtest

[Install]
WantedBy=multi-user.target
EOF

# enable the autostart for mongod.service and fishtest@.service
# check the log with: sudo journalctl -u fishtest@{6543..6546}.service
systemctl daemon-reload
systemctl enable mongod.service
systemctl enable fishtest@{6543..6546}.service

# start fishtest server
systemctl start mongod.service
systemctl start fishtest@{6543..6546}.service

# add some default users:
# "user00" (with password "user00"), as approver
# "user01" (with password "user01"), as normal user
sudo -i -u fishtest << 'EOF'
$VENV/bin/python << EOF0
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
EOF0
EOF

# write cron jobs
(crontab -l ; cat << EOF
# Restart server every six hours
20 */6 * * * systemctl restart fishtest@{6543..6546}.service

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

cat << EOF
connect a browser to:
http://$servername
EOF
```

#### Let's Encrypt setup script for Ubuntu 18.04
```bash
# sudo -H bash setup-certbot.sh 2>&1 | tee setup-certbot.sh.log
# install certbot to setup let's encrypt
# https://certbot.eff.org/
# requires a DNS and a fully qualified domain name as servername

apt update && apt install -y software-properties-common
add-apt-repository -y universe
add-apt-repository -y ppa:certbot/certbot
apt update && apt full-upgrade -y && apt autoremove -y && apt clean
apt install -y certbot python-certbot-nginx
apt update && apt full-upgrade -y && apt autoremove -y && apt clean
cat << EOF
to configure let's encrypt run:
sudo certbot --nginx
EOF
```

#### fishtest server script to test a PR/branch
Use this script to install the fishtest server to test a PR/branch

```bash
#!/bin/bash
# to test a PR/branch for fishtest simply run:
# sudo -H bash update-fishtest.sh 2>&1 | tee update-fishtest.sh.log
#
# to use fishtest open a browser and connect to:
# http://<ip-address>

time_stamp=$(date +%Y%m%d%H%M%S --utc -d '1 hour')
servername=$(hostname --all-ip-addresses)

systemctl stop fishtest@{6543..6546}

# download and prepare fishtest
sudo -i -u fishtest << EOF
tar -czvf fishtest.$time_stamp.tgz fishtest
rm -rf fishtest
git clone --single-branch --branch master https://github.com/glinscott/fishtest.git

cd fishtest
git config user.email "you@example.com"
git config user.name "Your Name"

# add here the upstream branch to be tested
#git remote add <your_upstream> https://github.com/<your_username>/fishtest
#git pull --no-edit <your_upstream> <your_branch>

# add here the PR/PRs to be tested
#git pull --no-edit origin pull/<PR_number>/head
#git pull --no-edit origin pull/<PR_number>/head

# pull some mandatory PRs for an up to date installation
# delete a pull if the PR will be committed upstream
# https://github.com/glinscott/fishtest/pull/43
# https://github.com/glinscott/fishtest/pull/383
# https://github.com/glinscott/fishtest/pull/394
git pull --no-edit origin pull/43/head
git pull --no-edit origin pull/383/head
git pull --no-edit origin pull/394/head
EOF

# setup fishtest
sudo -i -u fishtest << 'EOF'
virtualenv $VENV
$VENV/bin/pip install --upgrade pip setuptools wheel
cd /home/fishtest/fishtest/fishtest
$VENV/bin/pip install -e .
EOF

# start fishtest
systemctl start fishtest@{6543..6546}

cat << EOF
connect a browser to:
http://$servername
EOF
```

#### fishtest worker script to test a PR/branch
```
#!/bin/bash
test_folder=/<full_path>/__test_folder
virtual_env=$test_folder/env
rm -rf $test_folder
mkdir -p $virtual_env
cd $test_folder
git clone --single-branch --branch master https://github.com/glinscott/fishtest.git
cd fishtest
git config user.email "you@example.com"
git config user.name "Your Name"

# add here the upstream branch to be tested
#git remote add <your_upstream> https://github.com/<your_username>/fishtest
#git pull --no-edit <your_upstream> <your_branch>

# add here the PR/PRs to be tested
#git pull --no-edit origin pull/<PR_number>/head
#git pull --no-edit origin pull/<PR_number>/head

cd worker
arch_cpu=x86-64
if [ "$(g++ -Q -march=native --help=target | grep mpopcnt | grep enabled)" ] ; then
arch_cpu=x86-64-modern
elif [ "$(g++ -Q -march=native --help=target | grep mbmi2 | grep enabled)" ] ; then
arch_cpu=x86-64-bmi2
fi
echo "make profile-build ARCH=$arch_cpu COMP=gcc -j" > custom_make.txt

python3 -m venv $virtual_env
$virtual_env/bin/pip install --upgrade pip setuptools wheel
$virtual_env/bin/pip install requests

$virtual_env/bin/python3 worker.py --host <ip-address> --concurrency 3 user00 user00
```

#### fishtest mongodb: backup and restore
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