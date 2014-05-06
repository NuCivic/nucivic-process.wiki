## Launch and connect to a new build server instance

* Login to https://console.aws.amazon.com using the developer@nuams.co credential
* Select _Instances_ > _Launch Instance_ to begin creating a new instance.  Use the following information:
** Step 1 - AMI is nuams.lamp.20130828b
** Step 2 - Type is m1.small
** Step 3 - (leave defaults)
** Step 4 - Size should be 8 GiB.  Enable "Delete on Termination" checkbox.
** Step 5 - Optional, but ideally tag Name="ami-build $today's_date your_initials"
** Step 6 - Select the "22n80" security group to permit SSH and web access
** Step 7 - Use an existing key pair if you have one.  If you're not sure what this means, select "Create a new key pair" and save the resulting file somewhere secure.
* You should see an in-progress message and a link back to the AWS console.  Proceed when your new instance is in state "Running."
* Login to your new server's console using the following command:
`ssh -o PubKeyAuthentication=yes -o IdentitiesOnly=yes -i /PATH/TO/KEYFILE ubuntu@PUBLIC_DNS_ADDRESS`
* Run the following commands, accepting any defaults:
** `sudo apt-get update`
** `sudo apt-get upgrade`
** sudo reboot now

At this point, you should have a fully-functional and updated LAMP server ready for the DKAN installation.

## Install DKAN

### Create MySQL database
* Login to the server's phpMyAdmin console using the credentials: _root / mysqlrootpassword_
* Click Privileges > Add New User
* Complete the new user form with the following information:
** User name: text field // dkandb
** Host: Local  (will populate "localhost")
** Password: text field // dkandb
** Select the "Create database with same name and grant all privileges" radio button
** Click "Create user"
** Close phpMyAdmin

### Download and build DKAN
* Login to the server console using the ssh command from the preceding section
* Follow the DKAN installation instructions here:

https://drupal.org/project/dkan

* Once you've successfully built DKAN in the webroot folder, issue the following commands:
** sudo rm -rf /var/www
** sudo mv webroot /var/www
** sudo chown -R www-data:www-data /var/www/

### Installing DKAN

* Visit [your amazon instance's public DNS] in a web browser to trigger installation of DKAN
* Follow the prompts, using the dkandb/dkandb/dkandb credentials you created earlier
* Name and customize your site appropriately.  For Amazon AMIs, we use 
## Generate a new AMI

* XXXXXXXXXX


