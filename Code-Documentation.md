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