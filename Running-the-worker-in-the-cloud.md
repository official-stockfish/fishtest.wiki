# Running the worker in the cloud

If you have a credit card, an easy and safe way to run the worker is to rent (and pay) for computer time by launching compute instances at, for example, Amazon web services (aws). If you have never done this before, it is a great experience, and quite easy, but don't forget this bills your credit card (at a rate that you can control). Expect to pay a few dollar to try this out, a first time user might need 1-2h to get this going.

The following explains the process.

## Get your personal account and password for fishnet 

http://tests.stockfishchess.org/signup

make a note of your username and password, you will need it later.

## Get your personal account at Amazon web services (aws)

http://aws.amazon.com/

creating your account is free, but requires a credit card. Using your account on the correct hardware will cost (typically < 1$ / hour, for the high grade 18 core instance needed for fishtest). Keep your password and username secure (and use one that is different from the fishtest one!), it is needed to start and terminate compute instances.

## Starting instances to contribute to fishtest

with the above two user names and passwords, you can launch instances relatively easily. Ignore the wide variety of options offered by aws, the defaults will work fine.

### Create your instance

1. After login to aws, go to the EC2 dashboard.
2. Go to instances / spot requests : pricing history. Spot requests allow for getting 'spare time' at reduced cost. A spot instance might be terminated by aws, but this is no problem for fishtest. To optimize your cost find the region and zone which seems best for the 'instance type c4.8xlarge'. The region (EU/US/etc) can be selected on the top-right of the page. 
3. Go to instances / spot requests : request spot instances. 
4. Go through the various instance configuration steps
  1. Select (near the top of the list) AMI: Ubuntu Server 14.04 LTS (HVM), SSD Volume Type
     A suitable ami is currently ami-5189a661 (but this might change in the future), be sure to select ubuntu for the following scripts to work.
  2. Instance type: Compute optimized: c4.8xlarge
     It is essential to take this high-quality instance type, other instances will not perform nearly as well with fishtest. This choice limits the impact of running on virtualized hardware. Carefully check the name of the instance (that is c4.8xlarge, not c3.8xlarge).
  3. Next: Configure instance details:
     1. Number of instances: start with 1. The maximum aws allows by default is 20, but new aws users have [a lower limit](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-spot-limits.html).
     2. Maximum price: up to your budget, with a high bid, your instance will start earlier and run longer. Currently 0.4-0.5$/hour seems to work well.
     3. Request valid from / Request valid to : restrict the time duration of your bid (not your instance). Set this to better control how long you will be bidding, e.g. a 1 hour or 1 day range.
     4. Subnet: select the zone you prefer from a cost point of view, leave at default if no preference.
     5. A crucial step, open the 'advanced details' section (scroll to the bottom of the page, at the left) and fill out the 'User data' section with the following script (just copy and paste), where you replace USERNAME and PASSWORD (at the start of the script) with your fishtest username and password. Note that spaces, line breaks, etc. matter. The script updates the software and installs the essential tools, including fishtest. Furthermore, it disables hyperthreading as preferred for running fishtest.
        
        ````
        #!/bin/bash
        # replace USERNAME and PASSWORD with your fishtest username and password
        # the double quotes deal with symbols in username or password: don't delete they
        username="USERNAME"
        password="PASSWORD"
        
        # update software
        apt-get update -y
        apt-get install -y python git build-essential libqtcore4 unzip
        useradd -m fishtest
        sudo -i -u fishtest wget https://github.com/glinscott/fishtest/archive/master.zip
        
        # disable hyperthreads
        for cpunum in $(cat /sys/devices/system/cpu/cpu*/topology/thread_siblings_list | cut -s -d, -f2- | tr ',' '\n' | sort -un); do
             echo 0 > /sys/devices/system/cpu/cpu$cpunum/online
        done
    
        # if the 5min load average gets below 2.5 poweroff the instance
        # currently poweroff leads to (the expected) termination of the instance
        (
          # ignore first 5min
          sleep 300
          while [ true ]; do
            sleep 60
            loaded=`awk '{if ($2 > 2.5) {print 1} else {print 0}}' /proc/loadavg`
            if (( $loaded )); then
               echo `date` `cat /proc/loadavg` >> loadlog
            else
               poweroff
            fi
          done
        )&
        
        # generate a script for running fishtest
        cat << EOF > runscript.sh
        #!/bin/bash
        partitionid=0
        # partition the available cores in independent fishtest workers
        # the sum of the partitions should be 17 = the number of physical cores -1
        # the choice 3 14 is optimized for allowing both 7 threads and 1 thread runs
        for partition in 3 14
        do
          partitionid=\$((partitionid+1))
          mkdir part_\$partitionid
          cd part_\$partitionid
          unzip ../master.zip
          (
          # put fishtest in a loop restarting every 4h to deal with eventual hangs or crashes
          while [ true ]; do
            # some random delay to avoid starting too many fishtest workers at the same time
            sleep "\$((RANDOM%20)).\$((RANDOM%100))"
            timeout 4h python fishtest-master/worker/worker.py --concurrency \$partition "$username" "$password" >& out
          done
          ) &
          cd ..
        done
        wait
        EOF
        chmod a+rx runscript.sh
        
        # execute script
        sudo -i -u fishtest /bin/bash `pwd`/runscript.sh
        
        # if we come here, terminate
        poweroff
        ````
  4. Click Review and Launch, ignore the warnings.
  5. Click Launch
  6. You will not need to use the key pair, since you don't need to login. Select: Proceed without a key pair. Click: I acknowledge that I will not be able to connect.. Click: Request Spot Instances.
  7. View spot Instances. Here you see if/when your bid is successful, typically takes a few minutes to start (use the reload sign to reload the page as needed). Wait till the state becomes a green : 'active'.

### Manage your instance
   1. Within a few minutes of your spot instance starting, your username should appear in the list of Active machines, with 14 and 3 cores (depending on the choice of partition in the script, and provided there are pending/running tests). See http://tests.stockfishchess.org/tests . The flag will depend on the region you selected in aws. If your instance does not appear after a couple of minutes, or does not display non-zero MNps, termination might be in order.
   2. The instance will be terminated if no tests are available, or if fishtest is down.
   3. To manually terminate a running instance (and stop billing your credit card), go to the aws dashboard / instances / instances. You can right click the instance, and select instance state / terminate. Confirm that it is OK to lose all storage.
   4. Note that spot instances can be terminated by aws at anytime, if the maximum price you selected is not competitive anymore.
   5. To get an overview of your ec2 usage and costs, go to the aws dashboard / reports / EC2 Instance Usage Report
   