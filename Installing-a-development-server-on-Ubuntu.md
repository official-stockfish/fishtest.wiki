# Installing a development server on Ubuntu

Instructions to install a development fishtest server, tested working with Ubuntu 14.04 LTS and Ubuntu 15.10:

1. Make a clean install of Ubuntu in a virtual machine or start an EC2 instance of AWS (e.g. t2.micro)
2. Login to Ubuntu and create this script "setup-fishtest.sh"

  ````
  #!/bin/bash
  # to setup fishtest on Ubuntu, simply run: 
  # sudo bash setup-fishtest.sh
  #
  # to use fishtest connect to:
  # http://<ip-address>:6543
  
  # upgrade the system
  apt-get -y update
  apt-get -y upgrade
  
  # install other packages
  apt-get install -y build-essential unzip zsh
  apt-get install -y python python-dev python-pip python-numpy python-scipy python-zmq
  apt-get install -y apache2
  apt-get install -y mongodb-server
  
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
  @@ -66,4 +66,14 @@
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
  # this serves until pull #43 will be merged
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
  
  
  # setup fishtest
  cd /home/fishtest/fishtest/fishtest
  python setup.py develop
  cat /dev/null > /home/fishtest/fishtest.secret
  chown fishtest:fishtest /home/fishtest/fishtest.secret
  
  # start fishtest server
  sudo -i -u fishtest /home/fishtest/fishtest/fishtest/start.sh
  ````

3. Run the setup script using sudo

  ````
  sudo bash setup-fishtest.sh
  ````

4. Open a web browser using the ip_address of the fishtest server and the port 6543 (http://ip_address:6543) and create some tests with these users:
  1. user00 (with password user00), to approve test
  2. user01 (with password user01), to create test

5. Connect a worker using the ip_address of the fishtest server and the port 6543. To have multiple workers make some copies of "worker" folder. To automate the connection write a fishtest.cfg in each folder, here an example for user00

  ````
  [login]
  username = user00
  password = user00
  
  [parameters]
  host = <ip_address>
  port = 6543
  concurrency = 1
  ````

6. To debug the server, login on Ubuntu, run "start_dev.sh" using the commands below, and open a browser using the port 6542 (http://ip_address:6542)

  ````
  sudo su - fishtest
  cd fishtest/fishtest
  start_dev.sh
  ````

7. Some notes:
  1. the setup script installs only the strictly necessary packages using, when possible, the standard Ubuntu packages.
  2. the server is not able (for the moment) to make builds for windows workers. Install MinGW on windows in order to have the worker making native builds.