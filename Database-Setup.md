The next commands will install and setup mysql and phpmyadmin to be used for the application.

#### 1. Install MySQL with the command below. The script will setup MySQL with the database schema needed to run the application. It will also prompt you to set a mysql root password, and credentials to set a new user. 

When prompted for the username enter `app`

```
sh installMySQL.sh
```
Once the script is finished, your terminal should look like this:

```
Cleaning Up Database

Setting Up Live Schema

Securing Accounts
Password for root database access: 
Username for database access: [username]

Password for user [username] database access: 

MYSQL INSTALLED AND SECURED!
```

#### 2. We'll now install PHPMyAdmin. Simply execute the script below and refer to the explanation below when the installation expects user input.

```
sh installphpMyAdmin.sh
```
When you reach this screen, press **TAB** and **ENTER** (we don't want apache or lightppd selected!).

![alt text](https://github.com/MarkdaleMGMT/FullDeployment/blob/master/Tutorial_Pictures/phpmyadminskip.png "Skip Apache")
When you reach the screen below, choose yes by clicking **ENTER**

![alt text](https://github.com/MarkdaleMGMT/FullDeployment/blob/master/Tutorial_Pictures/phpmyadminyes.png "YES")

Enter a password for PHPMyAdmin account. This does not have to be the same as the mysql credentials you set before. PHPMyAdmin will use this password when you want to use the PHPMyAdmin account to view the database.

![alt text](https://github.com/MarkdaleMGMT/FullDeployment/blob/master/Tutorial_Pictures/phpmyadminpass.png "Password")

Your terminal should have this at the end:
```
phpMyAdmin available at: [ipAddress]/phpmyadmin
```
When you enter phpmyadmin through your browser, enter the username (i.e **app**) and password created in the MySQL setup

![alt text](https://github.com/MarkdaleMGMT/FullDeployment/blob/master/Tutorial_Pictures/phpmyadmin.png "phpmyadmin.png")

When you have successfully logged in, notice that the "live" database has been created for you.

![alt text](https://github.com/MarkdaleMGMT/FullDeployment/blob/master/Tutorial_Pictures/phpmyadminlive.png "live database")


[Next Step: 4. Backend Setup](https://github.com/MarkdaleMGMT/fulldeployment/wiki/Backend-setup)
