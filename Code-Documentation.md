This page is an explanation of how full deployment works. It will have small summaries of how each script/code connects with one another.

<details close>
<summary>Initial Setup</summary>
<br>

All of the files below will need be to be run once.

***swapfile.sh*** - This file allocates more RAM into the server. The system/server will shut down to make the OS recognize the new allocation.

***installDependancies.sh*** - Will install dependancies to run the application (NPM, Node, PM2, NGINX etc). Calls ufw.sh to configure firewall

***ufw.sh*** - Configures and enables the firewall for specific ports

***setupGit.sh*** - Sets up the git username and email.

</details>