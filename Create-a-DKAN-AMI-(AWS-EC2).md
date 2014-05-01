
## Launch and connect to a new build server instance

* Login to https://console.aws.amazon.com using the developer@nuams.co credential
* Select _Instances_ > _Launch Instance_ to begin creating a new instance.  Use the following information:
* * Step 1 - AMI is nuams.lamp.20130828b
* * Step 2 - Type is m1.small
* * Step 3 - (leave defaults)
* * Step 4 - Size should be 8 GiB.  Enable "Delete on Termination" checkbox.
* * Step 5 - Optional, but ideally tag Name="ami-build $today's_date your_initials"
* * Step 6 - Select the "22n80" security group to permit SSH and web access
* * Step 7 - Use an existing key pair if you have one.  If you're not sure what this means, select "Create a new key pair" and save the resulting file somewhere secure.
* You should see an in-progress message and a link back to the AWS console.  Proceed when your new instance is in state "Running."
* Login to your new server using the following command:
`ssh -o PubKeyAuthentication=yes -o IdentitiesOnly=yes -i /PATH/TO/KEYFILE ubuntu@PUBLIC_DNS_ADDRESS`
* Run the following commands, accepting any defaults:
* * `sudo apt-get update`
* * `sudo apt-get upgrade`
* * sudo reboot now

At this point, you should have a fully-functional and updated LAMP server ready for the DKAN installation.

## Install DKAN

* Login to the server's phpMyAdmin console using the 
* XXXXXXXXXXXXX
* XXXXXXXXXXXXX
* XXXXXXXXXXXXX
* Login to the server using the ssh command from the preceding section
* Follow the DKAN installation instructions here:

https://drupal.org/project/dkan

* Customize the instance as needed for this particular purpose.  

## Generate a new AMI

* XXXXXXXXXX



