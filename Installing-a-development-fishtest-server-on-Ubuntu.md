Instructions to install a development fishtest server, tested working with Ubuntu from 14.04 to 17.04.

1. Make a clean install of Ubuntu (virtual machine, cloud instance etc.)
2. Login to Ubuntu and write this script *setup-fishtest.sh*

  ```bash
  #!/bin/bash
  # to setup a fishtest server on Ubuntu, simply run: 
  # sudo bash setup-fishtest.sh
  #
  # to use fishtest open a browser and connect to:
  # http://<ip-address>:6543
  
  # install required packages
  apt update
  apt install -y unzip zsh
  apt install -y python python-dev python-pip python-numpy python-scipy python-zmq
  apt install -y mongodb-server
  
  pip install pyramid
  pip install waitress
  pip install boto
  pip install requests
  
  # create user fishtest
  useradd -m fishtest
  
  # download fishtest
  sudo -i -u fishtest wget https://github.com/glinscott/fishtest/archive/master.zip
  sudo -i -u fishtest unzip master.zip
  sudo -i -u fishtest mv fishtest-master fishtest
  
  
  # write and apply a patch to add some default users:
  # "user00" (with password "user00"), as approver
  # "user01" (with password "user01"), as normal user
  
  cat << EOF > users.patch
  diff -Naur fishtest-master/fishtest/fishtest/__init__.py fishtest/fishtest/fishtest/__init__.py
  --- fishtest-master/fishtest/fishtest/__init__.py	2016-01-03 18:42:35.000000000 +0100
  +++ fishtest/fishtest/fishtest/__init__.py	2016-01-06 22:12:12.404453300 +0100
  @@ -67,4 +67,14 @@
     config.add_route('api_request_spsa', '/api/request_spsa')
   
     config.scan()
  +  
  +  # IMPORTANT: use this code only to initialize a development site
  +  if not rundb.userdb.get_user('user00'):
  +    # add user00 as approver
  +    rundb.userdb.create_user('user00', 'user00', 'user00@user00.user00')     
  +    rundb.userdb.add_user_group('user00', 'group:approvers')
  +    #add user01 as normal user
  +    rundb.userdb.create_user('user01', 'user01','user01@user01.user01')
  +  ###
  +  
     return config.make_wsgi_app()
  EOF
  sudo -i -u fishtest patch -p0 < users.patch 
  
  
  # write and apply a patch to make Mako template working.
  # as of Pyramid 1.5, Mako templates are no longer configured by default.
  # see http://docs.pylonsproject.org/projects/pyramid/en/1.5-branch/whatsnew-1.5.html
  # this patch serves until pull #43 will be merged
  # https://github.com/glinscott/fishtest/pull/43
  
  cat << EOF > mako.patch
  diff -Naur fishtest-master/fishtest/fishtest/__init__.py fishtest/fishtest/fishtest/__init__.py
  --- fishtest-master/fishtest/fishtest/__init__.py	2016-01-03 18:42:35.000000000 +0100
  +++ fishtest/fishtest/fishtest/__init__.py	2016-01-06 22:04:07.467940700 +0100
  @@ -14,7 +14,9 @@
     config = Configurator(settings=settings,
                           session_factory=session_factory,
                           root_factory='fishtest.models.RootFactory')
  -
  +  
  +  config.include('pyramid_mako')
  +  
     # Authentication
     with open(os.path.expanduser('~/fishtest.secret'), 'r') as f:
       secret = f.read()
  diff -Naur fishtest-master/fishtest/setup.py fishtest/fishtest/setup.py
  --- fishtest-master/fishtest/setup.py	2016-01-03 18:42:35.000000000 +0100
  +++ fishtest/fishtest/setup.py	2016-01-06 21:41:12.401829500 +0100
  @@ -8,6 +8,7 @@
   requires = [
       'pyramid',
       'pyramid_debugtoolbar',
  +    'pyramid_mako',
       'waitress',
       'psutil',
       'pymongo',  
  EOF
  sudo -i -u fishtest patch -p0 < mako.patch
 
  # write and apply a patch to make pserve working.
  # with Pyramid 1.8.x the pserve options --monitor-restart was dropped.
  # see http://docs.pylonsproject.org/projects/pyramid/en/latest/pscripts/pserve.html
  # this patch serves until pull #106 will be merged
  # https://github.com/glinscott/fishtest/pull/106
  
  cat << EOF > pserve.patch
  diff -Naur fishtest-master/fishtest/start.sh fishtest/fishtest/start.sh
  --- fishtest-master/fishtest/start.sh   2017-02-16 17:24:54.000000000 -0800
  +++ fishtest/fishtest/start.sh  2017-04-16 06:58:11.841925890 -0700
  @@ -4,4 +4,4 @@
   pkill -f pserve
  
   cd /home/fishtest/fishtest/fishtest
  -nohup pserve --monitor-restart production.ini >nohup.out &
  +nohup pserve production.ini >nohup.out &
  EOF
  sudo -i -u fishtest patch -p0 < pserve.patch
   
  # setup fishtest
  cd /home/fishtest/fishtest/fishtest
  python setup.py develop
  cat /dev/null > /home/fishtest/fishtest.secret
  chown fishtest:fishtest /home/fishtest/fishtest.secret
  
  # install fishtest as systemd service
  cat << EOF > /etc/systemd/system/fishtest.service
  [Unit]
  Description=Fishtest Server: connect to port 6543
  After=multi-user.target
  
  [Service]
  Type=forking
  ExecStart=/home/fishtest/fishtest/fishtest/start.sh
  Restart=on-failure
  RestartSec=3
  User=fishtest
  WorkingDirectory=/home/fishtest/fishtest/fishtest
  
  [Install]
  WantedBy=graphical.target
  EOF

  # install also fishtest debug as systemd service
  cat << EOF > /etc/systemd/system/fishtest_dbg.service
  [Unit]
  Description=Fishtest Server Debug: connect to port 6542
  After=multi-user.target
  
  [Service]
  Type=simple
  ExecStart=/home/fishtest/fishtest/fishtest/start_dev.sh
  User=fishtest
  WorkingDirectory=/home/fishtest/fishtest/fishtest
  
  [Install]
  WantedBy=graphical.target
  EOF

  # enable the autostart for fishtest.service
  systemctl daemon-reload
  systemctl enable fishtest.service

  # start fishtest server
  systemctl start fishtest.service
  

  ```

3. Run the setup script using sudo

  ```
  sudo bash setup-fishtest.sh
  ```

4. Open a web browser using the ip_address of the fishtest server and the port 6543 (http://ip_address:6543/login) and create some tests with these users:
  * user00 (with password user00), to approve test
  * user01 (with password user01), to create test

5. Connect a worker using the ip_address of the fishtest server and the port 6543, to have multiple workers make some copies of *worker* folder.
  ```
  python worker.py --host <ip_address> --port 6543 --concurrency <n_cores> <username> <password>
  ```

6. To debug the server with the Pyramid Debug Toolbar, login on Ubuntu, use the following commands to start/stop the `fishtest_dbg.service`, and open a browser using the port 6542 (http://ip_address:6542).

  ```
  # start the debug session
  sudo systemctl start fishtest_dbg.service
  
  # stop the debug session
  sudo systemctl stop fishtest_dbg.service
  ```

7. Some notes:
  * the setup script installs only the strictly necessary packages using, when possible, the standard Ubuntu packages.
  * the server is not able to make builds for Windows workers. Follow [[Running the worker on Windows]] to install MinGW-w64 in order to have the worker making native Windows builds.