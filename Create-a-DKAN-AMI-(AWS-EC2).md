## Launch and connect to a new build server instance

* Login to https://console.aws.amazon.com using the developer@nuams.co credential
* Select _Instances_ > _Launch Instance_ to begin creating a new instance.  Use the following information:
 * Step 1 - AMI is nuams.lamp.20130828b
 * Step 2 - Type is m1.small
 * Step 3 - (leave defaults)
 * Step 4 - Size should be 8 GiB.  Enable "Delete on Termination" checkbox.
 * Step 5 - Optional, but ideally tag Name="ami-build $today's_date your_initials"
 * Step 6 - Select the "22n80" security group to permit SSH and web access
 * Step 7 - Use an existing key pair if you have one.  If you're not sure what this means, select "Create a new key pair" and save the resulting file somewhere secure.
* You should see an in-progress message and a link back to the AWS console.  Proceed when your new instance is in state "Running."
* Login to your new server's console using the following command:
`ssh -o PubKeyAuthentication=yes -o IdentitiesOnly=yes -i /PATH/TO/KEYFILE ubuntu@PUBLIC_DNS_ADDRESS`
* Run the following commands, accepting any defaults:
 * `sudo apt-get update`
 * `sudo apt-get upgrade`
 * sudo reboot now

At this point, you should have a fully-functional and updated LAMP server ready for the DKAN installation.

## Install DKAN on build server

### Create MySQL database
* Login to the server's phpMyAdmin console using the credentials: _root / mysqlrootpassword_
* Click Privileges > Add New User
* Complete the new user form with the following information:
 * User name: text field // dkandb
 * Host: Local  (will populate "localhost")
 * Password: text field // dkandb
 * Select the "Create database with same name and grant all privileges" radio button
 * Click "Create user"
 * Close phpMyAdmin

### Download and build DKAN
* Login to the server console using the ssh command from the preceding section
* Follow the DKAN installation instructions here:

https://drupal.org/project/dkan

* Once you've successfully built DKAN in the webroot folder, issue the following commands:
 * sudo rm -rf /var/www
 * sudo mv webroot /var/www
 * sudo chown -R www-data:www-data /var/www/

### Installing DKAN

* Visit [your amazon instance's public DNS] in a web browser to trigger installation of DKAN.
* Follow the prompts, using the dkandb/dkandb/dkandb credentials you created earlier.
* Name and customize your site appropriately.  For Amazon AMIs, we use "DKAN x.y (evaluation AMI)" where x.y is the major.minor version.
* Don't put a real address in the site email or admin email fields; use "nuams@example.com" or similar.
* Set username and password both to "admin" (no quotes).
* Set default country and time zone to "United States" and "America/New York" respectively.
* UNcheck the "Check for updates automatically" checkbox.
* Complete the installation and inspect the site to ensure it's operating properly

## Generate a new AMI from build server

Amazon AWS Marketplace requires specific security and operational tasks to be completed before an AMI can safely be shared to the public.  Essentially, we're deleting all system and user SSH keys. References:

* [Intro to AMI Marketplace](https://aws.amazon.com/marketplace/help/201231340/ref=help_ln_sibling)
* [Marketplace AMI Developers' Security Guide](https://aws.amazon.com/marketplace/help/200897460)
* [AWS help doc with extra security steps](https://aws.amazon.com/articles/0155828273219400)
* [Latest version of security/ops guidelines for Shared Linux AMIs](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/building-shared-amis.html)

### Secure the build instance

If you haven't already, review the four links above and then perform the steps outlined in the "Latest version of security/ops guidelines" document.  If there are any suggestions in any of the other materials not covered in that document, and you're unsure whether to follow those suggestions, contact a colleague from the DevOps team.

### Generate the AMI

* Return to the AWS Console and go to EC2 > Instances
* Select the build instance from the instance list
* From the Actions menu, select Create Image
* Complete the Create Image form with the following information:
 * Image name: DKAN 1.0-aws_eval-0  (or similar depending on version and build number)
 * Image description: built [today's date] for AWS evaluation
 * Leave other defaults and click "Create Image."
* Once dashboard indicates imaging is complete, proceed.

### Share the AMI

* In the AWS Console, go to EC2 > (Images >) AMIs
* Select your new AMI and click Actions > Copy AMI
* Set your destination region to US East (N. Virginia) and update your description to match the image description added in the previous step; click Copy Image
* In the confirmation message, click the link to view the AMI list in the US East region to see your copy progress.  
* When your AMI is listed as "Available," name it "DKAN x.y EVAL AMI"
* With your AMI selected, choose Actions > Modify Image Permissions
 * If this AMI will be publicly shared as an evaluation copy, choose Public
 * If this AMI will only be shared with Amazon partner entities or another private entity, select private and add the entities below:
 * Sharing IDs for Amazon entities are:
  * 679593333241 for AWS Marketplace (needs accompanying product load form submitted by FP)
  * 076768988311 for Amazon City on a Cloud (needs email to Sri @ Amazon notifying of new image)



