
***

# Steps to install Drupal 9 IITB Distribution

***

### Documentation Created On: 14th Feb 2019<br/>
### Documentation Last Updated On: 26th Sep 2022<br/>

***

### Operating system : Ubuntu 22.04 (Recommended)<br/>
### (We have not tested this distribution on other operating systems like Windows, CentOS, Mac and hence we do not support those yet)<br/>
### Apache Version: Apache/2.4.52 (Ubuntu)<br/>
### MySQL Version: 8.0.30 (Recommended)<br/>
### PHP FPM Version: 7.3 (Recommended)<br/>
### Composer Version: 2.2.6<br/>
### Drush Version: 8.4.11<br/>
### Distribution Release Version: ~9.3.0 (Latest)<br/>
------------------------------------------------------------------------------------------------
## Basic setup
1. Install basic apt packages
   ```
   sudo apt install git zip unzip
   ```
2. To check Linux version
	1. lsb_release -a
3. For Internet connection (if working on a server without internet)
	1. sudo apt-get install w3m
	2. w3m internet.iitb.ac.in (Login with your Ldap credentials)

## Installing Apache, PhP, and MySQL on Linux (LAMP) 

1. Please follow link to install PHP, FPM, and PHP modules
	1. Install basic packages
        ```
        sudo apt update
        sudo apt install libapache2-mod-fcgid software-properties-common
        ```
	2. Install PHP
        Version 8.1
        ```
        sudo apt install php8.1 libapache2-mod-php8.1
        sudo apt install php8.1-{fpm,cli,common,curl,bcmath,bz2,intl,gd,mbstring,mysql,zip,imagick,xml,zip,ldap,gettext,opcache}
        ```
	3. Setup PHP and restart Apache service 
        ```
        sudo a2enmod actions fcgid alias proxy_fcgi rewrite setenvif php8.1
        sudo a2enconf php8.1-fpm
        sudo systemctl restart apache2
        ```
2. Mysql installation needs some care. For Mysql Secure Installation follow this link https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-22-04
You must have created the root password of the MySQL server. Keep it safe, we will need it later.

## Configure apache for PHP

1. Set FPM using virtual host
	1. Edit /etc/apache2/sites-available/000-default.conf
        ``` 
        sudo nano /etc/apache2/sites-available/000-default.conf
        ```
	2. Add this after Document Root
        ```
        <Directory /var/www/html>
            Options -Indexes +FollowSymLinks +MultiViews
            AllowOverride All
            Require all granted
        </Directory>

        <FilesMatch \.php$>
            # 2.4.10+ can proxy to unix socket
            SetHandler "proxy:unix:/var/run/php/php8.1-fpm.sock|fcgi://localhost"
        </FilesMatch>
        ```
	3. Restart apache
        ```
        sudo systemctl restart apache2
        ```
	4. Note: Similar Procedure can be followed for setting up phpX.Y-fpm. Only replace sethandler line with 
        ```
        SetHandler "proxy:unix:/var/run/php/phpX.Y-fpm.sock|fcgi://localhost"
        ```
	5. In case If fpm service is not running,We might have to start it with
        ```
        sudo service php8.1-fpm start
        ```
2. Test FPM using php info function
	1. Move existing index.html 
        ```
        cd /var/www/html
        sudo mv index.html index.html.default
        ```
	2. Start editing new index.php
        ```
         sudo nano index.php 
        ```
	    1. Add this:
    		```
            <?php
            	phpinfo();
            ?>
            ```
	4. Change file ownership
    	```
         sudo chown $USER:www-data index.php
        ```
	6. Test index.php, Go to URL http://localhost/index.php
	7. Check PHP Version [Web Server php Version]

# Installing Composer and Drush
Composer and Drush are supporting tools of Drupal

1. Install composer (Follow instruction from https://getcomposer.org/download/ if the following composer does not work)
```
sudo apt install composer
```
2. Install drush
```
composer global require drush/drush
```

## Druapl+IITB theme installation

2. If new VM then change html folder permission
```
  cd /var/www/
  sudo chown $USER:www-data html
  sudo chmod -R 755 html
  cd html
```
3. Install IITB project
```
  composer create-project iitbombayweb/iitbdeptwebproject [projectname] [drupal distribution version]
```
projectname can be any custom project name. Get the latest drupal distribution version as mentioned on top of this document. Do not use square brackets when executing command. 

4. Adjust the installation
```
cd [projectname]
composer update
cp docroot/sites/default/default.settings.php docroot/sites/default/settings.php
sudo chown -R www-data:www-data docroot/
sudo mkdir docroot/sites/default/private
sudo chown -R $USER:www-data docroot/sites/default/private
sudo chmod -R 775 docroot/sites/default/private
sudo chmod -R g+s docroot/sites/default/private
```
During update, if notification comes for “Discard changes [y,n,v,d,s,?]?” then press “y”.

5. Create virtual host config
```
cd /etc/apache2/sites-available
sudo cp 000-default.conf projectname.conf
```
Edit [projectname].conf 
```
sudo nano projectname.conf
```
Add the following code. You need to add ServerName line. But, edit the DocumentRoot line and Directory line.
```
        ServerName www.[projectname].com
        DocumentRoot /var/www/html/[projectname]/docroot

        <Directory /var/www/html/[projectname]/docroot>
          Options -Indexes +FollowSymLinks +MultiViews
          AllowOverride All
          Require all granted
        </Directory>
```

5. Enable the website in apache2
```
sudo a2ensite [projectname]
sudo systemctl restart apache2
```
6. For accessing this site you may need to make entry in hosts file
```
sudo nano /etc/hosts
````
Insert the following code in the file
```
127.0.1.1 www.[projectname].com
```
The above modification is for testing only on the local machine.

7. Access www.[projectname].com on your browser, follow the instructions that will be provided and complete the installation procedure.
	1. While installing you will be  asked for DB name, DB username and DB password.
	3. Finally it will ask for site name, email, admin user name & admin pass

8. Edit /var/www/html/[projectname]/docroot/sites/default/settings.php. Add the following line in settings.php
```
            $settings['file_private_path'] = 'sites/default/private';
```
Clear cache of site to take effect
```
   cd /var/www/html/[projectname]/
   drush cr
```
9. (Recomnended) After site installation don’t forget to revert ownership
```
sudo chown -R $USER:www-data /var/www/html/projectname/docroot
```
Installation process completed! Cheers!

# Supporting commands

13. To install contrib modules
	1. [Do not use Drush or Drupal UI for contrib modules installation]
	2. cd /var/www/html/projectname
	3. composer require “drupal/project:~1.0”
14. To install custom theme/modules from github repository
	1. Repository must have composer.json
            We have to add composer.json file in our repo 
               [ 
                 "name": "repo_name",
                 "description": "Short description about repo",
                 "type": "drupal-theme" or 
                 "type": "drupal-module" ]
	2. Add url in project json
	3. composer require “username/projectname:dev-master”
15. To install libraries using package manager (Npm/ Bower)
	1. php7.3 /usr/localbin/composer config repositories.repo name git repo url
	2. php7.3 /usr/local/bin/composer require ‘package_manager/library_name:version'
16. To apply patches for drupal core/contrib modules
	1. php7.3 /usr/local/bin composer patch-enable
	2. composer patch-add drupal/modulename "Normal Desc" "patch/modulename/filename.patch"
	3. chown -R user:user patch/
	4. composer patch-list - you will see the all patch list composer install (Patch - A "patch file" is a specific kind of file that contains code that is used to modify one or more existing files for a Drupal module. The "patch" command is a Linux command that performs the patching operation.)
17. 
# Old instructions 

3. [old ignore] Setting up Lamp Installation
	1. Follow these links: https://help.ubuntu.com/community/Tasksel
	2. Using CLI: sudo tasksel install lamp-server
4. [old ignore] Old PHP instructions
 	1. Only needed for older versions (Not required, mcrypt is not required in PHP 7.2+)
        ```
        sudo apt install php7.3-mcrypt 
        ```
	2. Note: For php7.4 use php7.4 instead of php7.3. Reference: https://tecadmin.net/install-apache-php-fpm-ubuntu-18-04/
        ```
        sudo add-apt-repository -y ppa:ondrej/php
        sudo apt-get update
        sudo apt-get install php7.3 libapache2-mod-php7.3
        sudo apt-get install php7.3-{fpm,cli,common,curl,json,bcmath,bz2,intl,gd,mbstring,mysql,zip,imagick,xml,zip,ldap,gettext,opcache}
        ```
5. [old ignore] For Mysql Secure Installation follow this link https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-18-04

3. [old ignore] To set default PHP version for system use this command:
	1. sudo update-alternatives --config php
	2. Enable rewrite module for clean urls
	3. sudo a2enmod rewrite
	4. sudo systemctl restart apache2.service


3. [old ignore] Set path for drush sudo nano ~/.bashrc
```
export PATH="$HOME/.config/composer/vendor/drush/drush:$PATH"
``` 
10. [old ignore] Composer installation
	1. https://getcomposer.org/download/ [Follow step from b to d to this link]
	2. cd ~/
	3. php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
	4. php -r "if (hash_file('sha384', 'composer-setup.php') === 'e0012edf3e80b6978849f5eff0d4b4e4c79ff1609dd1e613307e16318854d24ae64f26d17af3ef0bf7cfb710ca74755a') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
	5. sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer
	6. php -r "unlink('composer-setup.php');"
	7. To check composer version
		1. composer -V
        8. Using composer form other users, If you get this error (The HOME or COMPOSER_HOME environment variable must be set for composer to run correctly) Then only run the command below
                1. export COMPOSER_HOME="$HOME/.config/composer";
	9. For slow composer TCP connections try this [Not recommended for composer 2 and Drupal 9 release]
		1. composer global require hirak/prestissimo
		2. If this error comes for a user only then do the following Error (Failed to initialize global composer: Composer could not find the config file)
			1. echo "{}" > /usr/local/bin/composer/composer.json
				(composer.json path could be different like ~/.config/composer/compose.json OR ~/.composer/composer.json)
	10. For slow download try this, [Not recommended for composer 2 and Drupal 9 release]
		1.composer config --global repo.packagist composer https://packagist.org
	11. To update global composer dependencies [Not recommended for composer 2 and Drupal 9 release]
		1. composer global update
11. [old ignore]Drush installation
	1. composer global require drush/drush:8.*
	2. sudo nano ~/.bashrc
		```
		#path for Drush
		export PATH="$HOME/.config/composer/vendor/drush/drush:$PATH"
		```
		(Use your own path if needed)
	3. source ~/.bashrc
	4. drush --version



4. [old ignore] php7.3 /usr/local/bin/composer create-project iitbombayweb/iitbdeptwebproject [projectname] [distribution_version]
		1. (Note : After Sometime It may ask to enter a token before continuing further. Follow this link to create your token https://help.github.com/en/github/authenticating-to-github/creating-a-personal-access-token-for-the-command-line)
		2. (One must have github account for creating token)
		3. (Projectname can be any custom project name)
		4. (Get the latest distribution version as mentioned on top of this document)
		5. (Do not use square brackets when executing command)
	6. cd projectname
	7. php7.3 /usr/local/bin/composer update
	8. If notification comes for “Discard changes [y,n,v,d,s,?]?” then press “y”
	9. Create virtual host config
	10. cd /etc/apache2/sites-available
	11. sudo cp 000-default.conf projectname.conf
	12. sudo nano projectname.conf
		```
        ServerName www.projectname.com
        DocumentRoot /var/www/html/projectname/docroot

        <Directory /var/www/html/projectname/docroot>
          Options -Indexes +FollowSymLinks +MultiViews
          AllowOverride All
          Require all granted
        </Directory>
      	```
	13. sudo a2ensite projectname
	14. sudo systemctl restart apache2.service
	15. For accessing this site you may need to make entry in hosts file
		1. sudo nano /etc/hosts
	16. cd /var/www/html/projectname
	17. Site installation requires www-data user to have write permissions to settings.php file, to simplify it just do the following
		1. sudo chown -R www-data:www-data docroot/
	18. Create a private files directory 
		1. sudo mkdir docroot/sites/default/private
		2. sudo chown -R user:www-data docroot/sites/default/private
		3. sudo chmod -R 775 docroot/sites/default/private
		4. sudo chmod -R g+s docroot/sites/default/private
	19. 


1. [old ignore] Create mysql user for project and give permissions for project database
     1. Create DB using root.(Only Admin can create this)
     2. grant all privileges on DBName.* to USERNAME@localhost identified by 'PASSWORD';
     3. flush privileges;
***