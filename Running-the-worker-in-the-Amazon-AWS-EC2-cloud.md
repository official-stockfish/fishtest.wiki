# Running the stockfish fishtest worker in the cloud

If you have a credit card, an easy and safe way to run the worker is to rent (and pay) for computer time by launching compute instances at, for example, Amazon Web Services (AWS) Elastic Compute Cloud (EC2). If you have never done this before, it is a great experience, and quite easy, but don't forget this bills your credit card (at a rate that you can monitor and control). Expect to pay a few dollars to try this out.  A conservative estimate is that a first-time user might need an hour to follow the instructions here and launch a compute instance.

The following explains the process.

## Get your personal account and password for fishtest 

http://tests.stockfishchess.org/signup

Make a note of your username and password, you will need them later.

## Get your personal account at Amazon Web Services (AWS)

http://aws.amazon.com/

Creating your Amazon Web Services (AWS) account is free, but requires a credit card. Using your account on the correct hardware will cost (typically < 50 cents per hour, for the high grade 18 core instance needed to run the worker). Register for AWS using a name and password that is different from the fishtest one!  Keep your AWS password and username secure.

## Starting instances to contribute to fishtest

With the above two user names and passwords, you can launch AWS Elastic Compute Cloud (EC2) instances relatively easily. Ignore the wide variety of options offered by AWS, the defaults will work fine.

### Create your instance

1. After login to AWS, go to the EC2 dashboard.
2. From the top right hand corner, select the geographic region where you will be launching your instance.  Note there are several geographic regions to choose from, and pricing of your instance will depend on the geographic region.  Once an instance is launched, it will continue to run in that geographic region.
3. Go to INSTANCES / Spot Requests : Pricing History. Spot requests allow for getting 'spare time' at reduced cost. A spot instance might be terminated by AWS, but this is no problem for fishtest. To optimize your cost you might iterate between steps 2 and 3-5 to find the region and zone which seems best for the 'instance type c4.8xlarge'. The region (EU/US/etc) can be selected on the top-right of the page.  Best (lowest) prices are typically available in the following geographic regions, so you might want to consider them first: US West (Oregon), US East (N. Virginia), EU (Ireland), Asia Pacific (Sydney).
4. Go to INSTANCES / Spot Requests : Request Spot Instances. 
5. Go through the various instance configuration steps:
  1. Select (near the top of the list) AMI: Ubuntu Server 14.04 LTS (HVM), SSD Volume Type.
     Be sure to select Ubuntu for the following scripts to work.
  2. Instance type: Compute optimized: c4.8xlarge.
     It is essential to take this high-quality instance type.  Other instances will not perform nearly as well with fishtest. This choice limits the impact of running on virtualized hardware. Carefully check the name of the instance (that is c4.8xlarge, not c3.8xlarge).
  3. Next: Configure instance details:
     1. Number of instances: start with 1. The maximum aws allows by default is 20, but new aws users have [a lower limit](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-spot-limits.html).
     2. Maximum price: up to your budget, with a high bid, your instance will start earlier and run longer. Currently 0.35-0.5$/hour seems to work well.
     3. Request valid from / Request valid to : restrict the time duration of your bid (not your instance). Set this to better control how long you will be bidding, e.g., a 1 hour or 1 day range.
     4. Subnet: select the zone you prefer from a cost point of view, leave at default if no preference.
     5. A crucial step, open the 'advanced details' section (scroll to the bottom of the page, at the left) and fill out the 'User data' section with the following script (just copy and paste), where you replace USERNAME and PASSWORD (at the start of the script) with your fishtest username and password. Note that spaces, line breaks, etc. matter. The script updates the software and installs the essential tools, including fishtest. Furthermore, it disables hyperthreading as preferred for running fishtest.
        
        ```bash
        #!/bin/bash
        # replace USERNAME and PASSWORD with your fishtest username and password
        # the double quotes deal with symbols in username or password: don't delete them
        username="USERNAME"
        password="PASSWORD"
        
        # update software
        apt update -y
        apt full-upgrade -y
        apt install -y python build-essential libqtcore4 unzip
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
        # the sum of the partitions should be 17 = the number of physical cores - 1
        # the choice 14 3 is optimized for allowing both 7 threads and 1 thread runs
        # start the workers in descending order wrt the number of cores
        # to minimize the time control error for the first batch of games
        # (the time control is adjusted according to the CPU load)
        for partition in 14 3
        do
          partitionid=\$((partitionid+1))
          mkdir part_\$partitionid
          cd part_\$partitionid
          unzip ../master.zip
          echo "make profile-build ARCH=x86-64-bmi2 COMP=gcc -j \$partition" > fishtest-master/worker/custom_make.txt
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
        ```
  4. Click Review and Launch, ignore the warnings.
  5. Click Launch
  6. You will not need to use the key pair, since you don't need to login. Select: Proceed without a key pair. Click: I acknowledge that I will not be able to connect.. Click: Request Spot Instances.
  7. View spot Instances. Here you see if/when your bid is successful, typically takes a few minutes to start (use the reload sign to reload the page as needed). Wait till the state becomes green : 'active'.

### Manage your instance
   1. Within a few minutes of your spot instance starting, your username should appear in the list of Active machines, with two workers, one with 14 and another with 3 cores (depending on the choice of partition in the script, and provided there are pending/running tests). See http://tests.stockfishchess.org/tests . The flag will depend on the region you selected in AWS EC2. If your instance does not appear after a couple of minutes, or does not display non-zero MNps, termination might be in order.
   2. The instance will be terminated if no tests are available, or if fishtest is down.
   3. To manually terminate a running instance (and stop billing your credit card), go to the AWS dashboard / instances / instances. You can right click the instance, and select instance state / terminate. Confirm that it is OK to lose all storage.
   4. Note that spot instances can be terminated by AWS at anytime, if the maximum price you selected is not competitive anymore.
   5. To get an overview of your EC2 usage and costs, go to the AWS dashboard / reports / EC2 Instance Usage Report
   