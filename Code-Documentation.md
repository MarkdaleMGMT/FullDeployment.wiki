This page is an explanation of how full deployment works. It will have small summaries of how each script/code connects with one another.

<details close>
<summary>Initial Setup</summary>
<br>

***swapFile.sh*** - Allocates more RAM into the server. The server will shutdown so that the OS can register the change. Refer here for more information [Allocating More Swap File](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Allocating-a-Swap-File)

***installDependancies.sh*** - Install all the dependancies needed to run the applications (Node, NPM, PM2, NGINX). Calls on ufw.sh to configure the firewall

***ufw.sh*** - Configure the firewall to enable specific ports.

***setupGit.sh*** - Initialize the git username and email for the server
</details>

<details close>
<summary>NGINX Setup</summary>
<br>

***setupNGINX.sh*** - Creates an NGINX configuration on `/etc/nginx/sites-available/main`
specific to hosting the backend server, frontend server, and frontend app. 

The default configuration is available on `/etc/nginx/sites-available/default`

</details>

<details close>
<summary>Database Setup</summary>
<br>

***setupNGINX.sh*** - Creates an NGINX configuration on `/etc/nginx/sites-available/main`
specific to hosting the backend server, frontend server, and frontend app. 

The default configuration is available on `/etc/nginx/sites-available/default`

</details>

<details close>
<summary>Backend Server Setup</summary>
<br>

***setupNGINX.sh*** - Creates an NGINX configuration on `/etc/nginx/sites-available/main`
specific to hosting the backend server, frontend server, and frontend app. 

The default configuration is available on `/etc/nginx/sites-available/default`

</details>

<details close>

<summary>Frontend Server Setup</summary>
<br>

***setupNGINX.sh*** - Creates an NGINX configuration on `/etc/nginx/sites-available/main`
specific to hosting the backend server, frontend server, and frontend app. 

The default configuration is available on `/etc/nginx/sites-available/default`

</details>


<summary>Frontend App Setup</summary>
<br>

***setupNGINX.sh*** - Creates an NGINX configuration on `/etc/nginx/sites-available/main`
specific to hosting the backend server, frontend server, and frontend app. 

The default configuration is available on `/etc/nginx/sites-available/default`

</details>


---

The scripts are not included in the main setup guide. They are used for niche cases

<details close>
<summary>Purge Methods</summary>
<br>

All these scripts are found in the purgeMethods folder in FullDeployment. You would run these if there is a specific problem with one of the components of the application. It will wipeout all instances of the software you're purging.

***cleanSSH.sh*** - When a server is restarted, you won't be able to ssh to the same server without clearing the old ssh keys. Run this script with the ip-address you are connecting to clear it.

***purgeMySQL.sh*** - When there is a problem with MySQL, run this program to delete MySQL from the system. Repeat the MySQL setup again.

***purgeNGINX.sh*** - NGINX may break so use this to remove NGINX. This will clear the NGINX folder(s) so you will need to installDependancies.sh again.

***purgePHPMyAdmin.sh*** - phpMyAdmin can break too so call this script to wipe out the installation of PHPMyAdmin. Repeat the phpmyadmin setup again
 
</details>