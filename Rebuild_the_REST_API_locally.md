## :octocat: Rebuild the REST API locally :octocat:
Install the REST API locally permits you to do some debug and try new configurations.

> ATTENTION
>
> Some features, like subscription with GitHub marketplace, can't be done with the local configuration.
>
> To do these actions you need to run manually the functions, in the previous example 

### Steps:
1. Install VirtualBox on the PC
2. Install Ubuntu
3. Install dependencies
4. Add PHP source code
5. Create server
6. Try REST API
7. Do the changes/ debug you want 

### 1. Install VirtualBox on the PC
For installation we suggest VirtualBox, a tool that allows you to create one or more virtual machines :computer:.
If any of these crashes, in any case, your PC will not lose data, at most you will have to restart it :smile:.

To install VirtualBox on your PC you need to:
- Get in into the UEFI
- Enable the function which name is like "Virtualization" (for each UEFI this step is different but similar)
- Save the configuration and restart the PC
- Go to the [VirtualBox website](https://www.virtualbox.org/)
- Press "Download"
- Run the downloaded file
- Follow the installation steps

### 2. Install Ubuntu
As the OS we suggest to use Ubuntu, because it is lightweight (for RAM and CPU) and it's free.

To install Ubuntu on VirtualBox you need to:
- Download the last LTS version of Ubuntu by the following link: [https://ubuntu.com/download/desktop](https://ubuntu.com/download/desktop)
> Now you can continue with the other steps during the download
- Open VirtualBox
- Press "New"
- Compile the form
    - As name put "rest-createstructure"
    - As Type: "Linux"
    - As version: "Ubuntu (64-bit)" or "Ubuntu (32-bit)"
    - Press "Next >"
- Set the RAM to use for the VirtualMachine, at most half of local RAM and press "Next >"
- Leave "Create a virtual hard disk now" and press "Create"
- Leave "VDI ..." and press "Next >"
- Leave "Dynamically allocated" and press "Next >"
- Change the hard disk memory, we suggest 16GB and press "Create"
> Make sure that Ubuntu download is finished before to continue
- On the VirtualBox console, selecting the created VM, press "Start"
- Select as start-up disk Ubuntu, already downloaded
    - Press the folder icon
    - Press "Add", in the top menu
    - Select the Ubuntu iso, the file will have a structure like "ubuntu-version-other_info.iso"
    - Press "Choose" and "Start"
- Follow the install steps (the installation needs some minutes)

### 3. Install dependencies
Now you have to install lamp (Linux Apache MySQL (DB) PHP) on the VM.
> We suggest you to open this guide on the virtual machine, so you can copy and paste easlier the following commands. 

To install Dependes on the Virtual Machine you need to:
- On the VM (Virtual Machine) open the terminal ()
- On the terminal paste Reading package lists...
Building dependency tree...
Reading state information...
curl is already the newest version (7.68.0-1ubuntu2.7).
git is already the newest version (1:2.33.1-0ppa1~ubuntu20.04.1).
Some packages could not be installed. This may mean that you have
requested an impossible situation or if you are using the unstable
distribution that some required packages have not yet been created
or been moved out of Incoming.
The following information may help to resolve the situation:

The following packages have unmet dependencies:
 libapache2-mod-php : Depends: libapache2-mod-php7.4 but it is not going to be installed and press enter (you have to insert your password)
- On the terminal paste Reading package lists...
Building dependency tree...
Reading state information...
The following additional packages will be installed:
  dbconfig-common dbconfig-mysql icc-profiles-free libjs-openlayers
  libjs-sphinxdoc libjs-underscore php-google-recaptcha php-mysql
  php-phpmyadmin-motranslator php-phpmyadmin-shapefile
  php-phpmyadmin-sql-parser php-phpseclib php-psr-cache php-psr-container
  php-psr-log php-symfony-cache php-symfony-cache-contracts
  php-symfony-expression-language php-symfony-service-contracts
  php-symfony-var-exporter php-tcpdf php-twig php-twig-extensions
Suggested packages:
  php-dbase php-libsodium php-mcrypt php-symfony-service-implementation
  php-twig-doc php-symfony-translation php-recode php-gd2
  php-pragmarx-google2fa php-bacon-qr-code php-samyoul-u2f-php-server
Recommended packages:
  php-mcrypt
The following NEW packages will be installed:
  dbconfig-common dbconfig-mysql icc-profiles-free libjs-openlayers
  libjs-sphinxdoc libjs-underscore php-google-recaptcha php-mysql
  php-phpmyadmin-motranslator php-phpmyadmin-shapefile
  php-phpmyadmin-sql-parser php-phpseclib php-psr-cache php-psr-container
  php-psr-log php-symfony-cache php-symfony-cache-contracts
  php-symfony-expression-language php-symfony-service-contracts
  php-symfony-var-exporter php-tcpdf php-twig php-twig-extensions phpmyadmin
0 upgraded, 24 newly installed, 0 to remove and 53 not upgraded.
Need to get 14.8 MB of archives.
After this operation, 67.7 MB of additional disk space will be used.
Get:1 http://azure.archive.ubuntu.com/ubuntu focal/universe amd64 dbconfig-common all 2.0.13 [586 kB]
Get:2 http://azure.archive.ubuntu.com/ubuntu focal/universe amd64 dbconfig-mysql all 2.0.13 [1136 B]
Get:3 http://azure.archive.ubuntu.com/ubuntu focal/main amd64 icc-profiles-free all 2.0.1+dfsg-1 [549 kB]
Get:4 http://azure.archive.ubuntu.com/ubuntu focal-updates/main amd64 libjs-underscore all 1.9.1~dfsg-1ubuntu0.20.04.1 [99.5 kB]
Get:5 http://azure.archive.ubuntu.com/ubuntu focal/main amd64 libjs-sphinxdoc all 1.8.5-7ubuntu3 [97.1 kB]
Get:6 http://azure.archive.ubuntu.com/ubuntu focal/universe amd64 php-google-recaptcha all 1.2.3-1 [8500 B]
Get:7 http://azure.archive.ubuntu.com/ubuntu focal/main amd64 php-mysql all 2:7.4+75 [2000 B]
Get:8 http://azure.archive.ubuntu.com/ubuntu focal/universe amd64 php-psr-cache all 1.0.1-2 [5300 B]
Get:9 http://azure.archive.ubuntu.com/ubuntu focal/universe amd64 php-psr-log all 1.1.2-1 [8268 B]
Get:10 http://azure.archive.ubuntu.com/ubuntu focal/universe amd64 php-symfony-cache-contracts all 1.1.8-1 [6504 B]
Get:11 http://azure.archive.ubuntu.com/ubuntu focal/universe amd64 php-psr-container all 1.0.0-2 [3352 B]
Get:12 http://azure.archive.ubuntu.com/ubuntu focal/universe amd64 php-symfony-service-contracts all 1.1.8-1 [7192 B]
Get:13 http://azure.archive.ubuntu.com/ubuntu focal/universe amd64 php-symfony-var-exporter all 4.3.8+dfsg-1ubuntu1 [18.4 kB]
Get:14 http://azure.archive.ubuntu.com/ubuntu focal/universe amd64 php-symfony-cache all 4.3.8+dfsg-1ubuntu1 [50.1 kB]
Get:15 http://azure.archive.ubuntu.com/ubuntu focal/universe amd64 php-symfony-expression-language all 4.3.8+dfsg-1ubuntu1 [20.3 kB]
Get:16 http://azure.archive.ubuntu.com/ubuntu focal/universe amd64 php-phpmyadmin-motranslator all 5.0.0-1 [12.2 kB]
Get:17 http://azure.archive.ubuntu.com/ubuntu focal/universe amd64 php-phpmyadmin-shapefile all 2.1-3 [10.6 kB]
Get:18 http://azure.archive.ubuntu.com/ubuntu focal/universe amd64 php-phpmyadmin-sql-parser all 4.6.1-2 [70.4 kB]
Get:19 http://azure.archive.ubuntu.com/ubuntu focal/universe amd64 php-phpseclib all 2.0.23-2 [182 kB]
Get:20 http://azure.archive.ubuntu.com/ubuntu focal/universe amd64 php-tcpdf all 6.3.5+dfsg1-1 [7791 kB]
Get:21 http://azure.archive.ubuntu.com/ubuntu focal/universe amd64 php-twig all 2.12.5-1 [98.8 kB]
Get:22 http://azure.archive.ubuntu.com/ubuntu focal/universe amd64 php-twig-extensions all 1.5.4-1 [10.6 kB]
Get:23 http://azure.archive.ubuntu.com/ubuntu focal/universe amd64 libjs-openlayers all 2.13.1+ds2-7 [715 kB]
Get:24 http://azure.archive.ubuntu.com/ubuntu focal/universe amd64 phpmyadmin all 4:4.9.5+dfsg1-2 [4426 kB]
Preconfiguring packages ...
Fetched 14.8 MB in 1s (17.0 MB/s)
Selecting previously unselected package dbconfig-common.
(Reading database ... (Reading database ... 5%(Reading database ... 10%(Reading database ... 15%(Reading database ... 20%(Reading database ... 25%(Reading database ... 30%(Reading database ... 35%(Reading database ... 40%(Reading database ... 45%(Reading database ... 50%(Reading database ... 55%(Reading database ... 60%(Reading database ... 65%(Reading database ... 70%(Reading database ... 75%(Reading database ... 80%(Reading database ... 85%(Reading database ... 90%(Reading database ... 95%(Reading database ... 100%(Reading database ... 232917 files and directories currently installed.)
Preparing to unpack .../00-dbconfig-common_2.0.13_all.deb ...
Unpacking dbconfig-common (2.0.13) ...
Selecting previously unselected package dbconfig-mysql.
Preparing to unpack .../01-dbconfig-mysql_2.0.13_all.deb ...
Unpacking dbconfig-mysql (2.0.13) ...
Selecting previously unselected package icc-profiles-free.
Preparing to unpack .../02-icc-profiles-free_2.0.1+dfsg-1_all.deb ...
Unpacking icc-profiles-free (2.0.1+dfsg-1) ...
Selecting previously unselected package libjs-underscore.
Preparing to unpack .../03-libjs-underscore_1.9.1~dfsg-1ubuntu0.20.04.1_all.deb ...
Unpacking libjs-underscore (1.9.1~dfsg-1ubuntu0.20.04.1) ...
Selecting previously unselected package libjs-sphinxdoc.
Preparing to unpack .../04-libjs-sphinxdoc_1.8.5-7ubuntu3_all.deb ...
Unpacking libjs-sphinxdoc (1.8.5-7ubuntu3) ...
Selecting previously unselected package php-google-recaptcha.
Preparing to unpack .../05-php-google-recaptcha_1.2.3-1_all.deb ...
Unpacking php-google-recaptcha (1.2.3-1) ...
Selecting previously unselected package php-mysql.
Preparing to unpack .../06-php-mysql_2%3a7.4+75_all.deb ...
Unpacking php-mysql (2:7.4+75) ...
Selecting previously unselected package php-psr-cache.
Preparing to unpack .../07-php-psr-cache_1.0.1-2_all.deb ...
Unpacking php-psr-cache (1.0.1-2) ...
Selecting previously unselected package php-psr-log.
Preparing to unpack .../08-php-psr-log_1.1.2-1_all.deb ...
Unpacking php-psr-log (1.1.2-1) ...
Selecting previously unselected package php-symfony-cache-contracts.
Preparing to unpack .../09-php-symfony-cache-contracts_1.1.8-1_all.deb ...
Unpacking php-symfony-cache-contracts (1.1.8-1) ...
Selecting previously unselected package php-psr-container.
Preparing to unpack .../10-php-psr-container_1.0.0-2_all.deb ...
Unpacking php-psr-container (1.0.0-2) ...
Selecting previously unselected package php-symfony-service-contracts.
Preparing to unpack .../11-php-symfony-service-contracts_1.1.8-1_all.deb ...
Unpacking php-symfony-service-contracts (1.1.8-1) ...
Selecting previously unselected package php-symfony-var-exporter.
Preparing to unpack .../12-php-symfony-var-exporter_4.3.8+dfsg-1ubuntu1_all.deb ...
Unpacking php-symfony-var-exporter (4.3.8+dfsg-1ubuntu1) ...
Selecting previously unselected package php-symfony-cache.
Preparing to unpack .../13-php-symfony-cache_4.3.8+dfsg-1ubuntu1_all.deb ...
Unpacking php-symfony-cache (4.3.8+dfsg-1ubuntu1) ...
Selecting previously unselected package php-symfony-expression-language.
Preparing to unpack .../14-php-symfony-expression-language_4.3.8+dfsg-1ubuntu1_all.deb ...
Unpacking php-symfony-expression-language (4.3.8+dfsg-1ubuntu1) ...
Selecting previously unselected package php-phpmyadmin-motranslator.
Preparing to unpack .../15-php-phpmyadmin-motranslator_5.0.0-1_all.deb ...
Unpacking php-phpmyadmin-motranslator (5.0.0-1) ...
Selecting previously unselected package php-phpmyadmin-shapefile.
Preparing to unpack .../16-php-phpmyadmin-shapefile_2.1-3_all.deb ...
Unpacking php-phpmyadmin-shapefile (2.1-3) ...
Selecting previously unselected package php-phpmyadmin-sql-parser.
Preparing to unpack .../17-php-phpmyadmin-sql-parser_4.6.1-2_all.deb ...
Unpacking php-phpmyadmin-sql-parser (4.6.1-2) ...
Selecting previously unselected package php-phpseclib.
Preparing to unpack .../18-php-phpseclib_2.0.23-2_all.deb ...
Unpacking php-phpseclib (2.0.23-2) ...
Selecting previously unselected package php-tcpdf.
Preparing to unpack .../19-php-tcpdf_6.3.5+dfsg1-1_all.deb ...
Unpacking php-tcpdf (6.3.5+dfsg1-1) ...
Selecting previously unselected package php-twig.
Preparing to unpack .../20-php-twig_2.12.5-1_all.deb ...
Unpacking php-twig (2.12.5-1) ...
Selecting previously unselected package php-twig-extensions.
Preparing to unpack .../21-php-twig-extensions_1.5.4-1_all.deb ...
Unpacking php-twig-extensions (1.5.4-1) ...
Selecting previously unselected package libjs-openlayers.
Preparing to unpack .../22-libjs-openlayers_2.13.1+ds2-7_all.deb ...
Unpacking libjs-openlayers (2.13.1+ds2-7) ...
Selecting previously unselected package phpmyadmin.
Preparing to unpack .../23-phpmyadmin_4%3a4.9.5+dfsg1-2_all.deb ...
Unpacking phpmyadmin (4:4.9.5+dfsg1-2) ...
Setting up php-mysql (2:7.4+75) ...
Setting up php-phpmyadmin-shapefile (2.1-3) ...
Setting up php-psr-container (1.0.0-2) ...
Setting up php-symfony-service-contracts (1.1.8-1) ...
Setting up dbconfig-common (2.0.13) ...

Creating config file /etc/dbconfig-common/config with new version
Setting up php-phpseclib (2.0.23-2) ...
Setting up icc-profiles-free (2.0.1+dfsg-1) ...
Setting up php-psr-cache (1.0.1-2) ...
Setting up php-phpmyadmin-sql-parser (4.6.1-2) ...
Setting up php-twig (2.12.5-1) ...
Setting up php-psr-log (1.1.2-1) ...
Setting up php-twig-extensions (1.5.4-1) ...
Setting up libjs-openlayers (2.13.1+ds2-7) ...
Setting up php-google-recaptcha (1.2.3-1) ...
Setting up php-symfony-var-exporter (4.3.8+dfsg-1ubuntu1) ...
Setting up libjs-underscore (1.9.1~dfsg-1ubuntu0.20.04.1) ...
Setting up php-symfony-cache-contracts (1.1.8-1) ...
Setting up php-tcpdf (6.3.5+dfsg1-1) ...
Setting up dbconfig-mysql (2.0.13) ...
Setting up php-symfony-cache (4.3.8+dfsg-1ubuntu1) ...
Setting up php-symfony-expression-language (4.3.8+dfsg-1ubuntu1) ...
Setting up libjs-sphinxdoc (1.8.5-7ubuntu3) ...
Setting up php-phpmyadmin-motranslator (5.0.0-1) ...
Setting up phpmyadmin (4:4.9.5+dfsg1-2) ...
Determining localhost credentials from /etc/mysql/debian.cnf: succeeded.
dbconfig-common: writing config to /etc/dbconfig-common/phpmyadmin.conf

Creating config file /etc/dbconfig-common/phpmyadmin.conf with new version

Creating config file /etc/phpmyadmin/config-db.php with new version
ERROR 2002 (HY000): Can't connect to local MySQL server through socket '/var/run/mysqld/mysqld.sock' (2).
unable to connect to mysql server.
error encountered creating user:
ERROR 2002 (HY000): Can't connect to local MySQL server through socket '/var/run/mysqld/mysqld.sock' (2)
dbconfig-common: phpmyadmin configure: noninteractive fail.
dbconfig-common: phpmyadmin configure: ignoring errors from here forwards
populating database via sql...  done.
dbconfig-common: flushing administrative password
Processing triggers for hicolor-icon-theme (0.17-2) ...
Processing triggers for man-db (2.9.1-1) ...
Enabling conf phpmyadmin.
To activate the new configuration, you need to run:
  systemctl reload apache2
    - leave "apache2" in the selecting menu
    - when required select "\<Yes\>"
    - set a password for phpmyadmin, after that select "\<Ok\>"
- Check the installation opening Firefox (the first item in the left menu bar) and as link put 
- If it works check also  as link, better if in a new tab
    - To do the login here put "phpmyadmin" ad username and the password you setted a while go
### 4. Add PHP source code
To add the PHP source code on VirtualBox you need to:
- Go back to the terminal and type 
- Generate GPG key:  and insert your data (DO NOT PUT ANY PASSWORD)
- On the terminal type  (Replace in the string <YOUR_EMAIL> with your email) and copy the result (to copy Ctrl + Alt + C)
- Type  and replace <PUBLIC_KEY> with the copied text (to paste Ctrl + Alt + V) and save (Ctrl + X => Y => Enter)
- On the terminal type  (Replace in the string <YOUR_EMAIL> with your email) and copy the result (to copy Ctrl + Alt + C)
- Type  and replace <PRIVATE_KEY> with the copied text (to paste Ctrl + Alt + V) and save (Ctrl + X => Y => Enter)

### 5. Add DB basic structure
Now you will create a DB and the basic structure.

To do that you need to:
- Go back to the phpmyadmin page
- On the hight menu select "SQL"
- Copy [this](https://raw.githubusercontent.com/createstructure/rest-createstructure/v10-beta/db/database.sql) and paste it in the box
- Press "Go"

### 6. Use REST API

To use the REST API you need to:
- On the terminal write: , replacing <INSERT_YOUR_REQUEST> with your request, see requests rupported [here](https://github.com/createstructure/rest-createstructure/wiki/REST-Actions)

### 7. Do the changes/ debug you want 
Now you can try any changes you want and, if you want, improve the REST API (using [Issues](https://github.com/createstructure/rest-createstructure/issues), [Pull requests](https://github.com/createstructure/rest-createstructure/pulls), or if you want to suggest/ discuss on how to improve [Discussion](https://github.com/createstructure/rest-createstructure/discussions))

