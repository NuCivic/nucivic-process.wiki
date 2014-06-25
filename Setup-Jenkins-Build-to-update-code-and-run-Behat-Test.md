# Setup up Jenkins

I basically follow this gist -> https://gist.github.com/tehfoo/3708738 -> but i implement a few customisations for our use case. 

The following are detailed instructions to setup more test scenarios for our projects in jenkins.nuamsdev.com.

We want to:

+ Update the dev instance code on every new commit that get to master
+ Run test suite agains the dev instance

## Base Setup

### Unix Users

All the testing is happening in passy.nuamsdev.com. To simplify setup i give jenkins@nuamsdev.com access to webadmin@nuamsdev.com. The idea behind this is that i don't need to leverage permissions on jenkins@nuamsdev.com (the user running the jenkins instance) and i could login as webadmin from jenkins to do stuff like this:

```bash
# Update dev instance code
ssh -t webadmin@renault.nuamsdev.com "cd /var/www/usda_dev; git fetch; git pull --rebase origin master"
```

### Configure github user

We are using **nuamsmachine** to do all the heavy lifting interacting with github.
We needed two ssh keys mapped to that github user:

+ jenkins@nuamsdev.com (for github jenkins webhook)
+ webadmin@nuamsdev.com (for the actual pulling on renault and bin/behat execution)

### Configure github repo

+ Go to **<github_repo_url>/settings**

![screen shot 2014-06-23 at 8 25 27 pm](https://cloud.githubusercontent.com/assets/428070/3365411/b730cf12-fb2d-11e3-9142-71d19d19b720.png)

+ Click on **Webhooks & Services**

![screen shot 2014-06-23 at 8 26 28 pm](https://cloud.githubusercontent.com/assets/428070/3365419/d89158f2-fb2d-11e3-9cc7-5a6cb58fceec.png)

+ Click on  **Add service** and choose **Jenkins (Github Plugin)**

![screen shot 2014-06-23 at 8 27 37 pm](https://cloud.githubusercontent.com/assets/428070/3365427/0414d490-fb2e-11e3-90ed-04d7f0a1f499.png)

+ Add **http://jenkins:4pXugzMPqRqY_P@jenkins.nuamsdev.com/github-webhook/** as the **Jenkins hook url**

![screen shot 2014-06-23 at 8 36 34 pm](https://cloud.githubusercontent.com/assets/428070/3365493/463ff1fa-fb2f-11e3-8653-d327653158e6.png)

### Update drush aliases in passy

Add aliases locally, test that they work and push to nuams-drush repo and update aliases in passy:

```bash
cd nuams_drush
git pull --rebase origin master
```

### Clone usda repo in renault

I've setup the ~/TESTS folder to hold a clone of the repos we are testing. The repo clone is there to just use the **test** folder for the repo and easily update its content with git. 

```bash
cd ~/TESTS
git clone git@github.com:nuams/usda-nal.git usda
```

## Jenkins setup

Click on **New Item** in the homepage

![screen shot 2014-06-23 at 8 40 55 pm](https://cloud.githubusercontent.com/assets/428070/3365570/92be55ac-fb30-11e3-9472-484085fc6362.png)

### Fill Field Values

| Field | Value |
|--------|---------|
| Project Name | USDA Test Suite |
| Github Project | https://github.com/nuams/usda-nal/ | 
| Source Code Management | git |
| Source Code Management / git / Repositories / Repository URL | git@github.com:nuams/usda-nal.git
| Source Code Management / git / Repositories / Branches to build | master |
| Build Triggers / Build when a change is pushed to GitHub | checked |

### Add Build Steps 

#### Update composer dependencies (Execute Shell)

```bash
ssh -t webadmin@passy.nuamsdev.com "cd ~/TESTS/usda/test; /usr/local/bin/composer update;"
```

#### Update dev site codebase (Execute Shell)

```bash
ssh -t webadmin@renault.nuamsdev.com "cd /var/www/usda_dev; git fetch; git pull --rebase origin master"
```

#### Run test suite (Execute Shell)

```bash
ssh -t webadmin@passy.nuamsdev.com "cd ~/TESTS/usda; cd test; bin/behat"
```