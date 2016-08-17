# juddfoundation
juddfoundation.org's redesigned wordpress site

##Workflow Process
* *External Partners: Fork a copy of the repository.*
* Create a new branch for each feature.
* Develop and test locally, on the environment outlined below.
* Commit your changes to your branch.
* Initiate a pull request when the changes are ready. (If needed: https://help.github.com/articles/using-pull-requests/)
* SubjectMatter team will review and merge your requests.

## Server Details
JUDD runs on the latest version of WordPress - 4.6 
* PHP 5.6 
* MySQL 5.5. 
* AWS EC2 instance with the Amazon Linux AMI 2016.03 release
 
## Local Environment Setup
* Download Vagrant
* Download VirtualBox
* Clone this vagrant file and follow the setup instructions in the readme file: https://github.com/ivcreative/Vagrant-scotch-lamp
   * This has the needed versions of PHP and MySQL.
   * Edit the vagrant file to set up your local domain – be sure to also name your database the same domain.
   * Upon provisioning, it will create a folder with the domain, and inside a db and public folder.
   * Run vagrant up – you should be live!
   * Edit your host file to set up your local domain.
   * Set up your MySQL databse by vagrant ssh into the local server.
   * Install the latest wordpress in the root of your public folder.

Here is a step-by-step of the local install process:
https://gist.github.com/laurenburton/2f53c83c648590bb22a6d52e678ffb58
 
## The Repository
This repository only contains files in the wp-content folder – theme and plugins - and a database backup in the shared_dev branch.
 
* Built using underscores
* Uses SASS and Gulp