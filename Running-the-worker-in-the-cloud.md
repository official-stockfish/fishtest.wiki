# Running the worker in the cloud

If you have a credit card, an easy and safe way to run the worker is to rent (and pay) for computer time by launching compute instances at, for example, Amazon web services (aws). If you have never done this before, it is a great experience, and quite easy, but don't forget this bills your credit card (at a rate that you can control). The following explains the process.

## Get your personal account and password for fishnet 

http://tests.stockfishchess.org/signup

make a note of your username and password, you will need it later.

## Get your personal account and Amazon web services (aws)

http://aws.amazon.com/

creating your account is free, but requires a credit card. Using your account on the correct hardware will cost (typically < 1$ / hour, for the high grade 18 core instance needed for fishtest). Keep your password and username secure (and different from fishtest one!), it is needed to start and terminate compute instances.

## starting instances to contribute to fishtest

with the above two user names and passwords, you can launch instances relatively easily. Ignore the wide variety of options offered by aws, the defaults will work fine.

### create your instance

1. After login to aws, go to the EC2 dashboard.
2. Go to instances / spot requests : request spot instances
3. Go through the various steps
  1. select AMI: Ubuntu Server 14.04 LTS (HVM), SSD Volume Type (ami-5189a661)
     this is one of the top AMIs, make sure it is ubuntu for the following bits to work.
  2. Instance type: c4.8xlarge
     It is essential to take this high-quality instance type, other instances will now perform nearly as well for fishtest, which otherwise will not function accurately.
  3. Configure instance details:
     TODO


