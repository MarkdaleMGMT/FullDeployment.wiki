**Before getting started, make sure you are connected to the server via an SSH client, check ***Setup for remote instance*** in [Dev Environment Setup](https://github.com/MarkdaleMGMT/frontend-app/wiki/Dev-Environment-Setup) for more information on connceting to an SSH client.**

The following scripts will set up your server to be ready for development and deployment:

#### 1. First, let's clone the repository and cd into it

```
git clone https://github.com/MarkdaleMGMT/FullDeployment.git
cd FullDeployment
```

#### 2. We'll now allocate more ram for the server by extending the RAM to the hard disk. Your server is expected to shutdown after you type the command and you will be logged out.

```
sh swapFile.sh
```
Log back in to your server.

#### 3. SSH back into the server and cd back into FullDeployment

```
cd ~/FullDeployment
```

#### 4. To push changes from the server we need to set the git username and password. Replace [username] or [email] as desired, or leave blank to be filled with server information

```
sh setupGit.sh [username] [email]
```

#### 5. Next, we're going to clone the repos for the project. Replace _**<transaction_methods_branch>**_ ,  _**<frontend_server_branch>**_ and _**<frontend_app_branch>**_ with the corresponding branch names.

```
sh cloneRepos.sh <transaction_methods_branch> <frontend_server_branch> <frontend_app_branch>
```

Sample command:
```
sh cloneRepos.sh develop develop develop
```

#### 6. Let's install all the Node, PM2, NGINX dependencies to run the application. This script will also set up and enable the firewall 

```
sh installDependancies.sh
```
The terminal should show this at the end

```
You can now access your default nginx website here
[Your IP Address]
```

If you access this address, you should see the default NGINX website

![alt text](https://github.com/MarkdaleMGMT/FullDeployment/blob/master/Tutorial_Pictures/installDependanciesNGINX.png "Defualt NGINX PAGE")


[Next Step: 2.NGINX Setup](https://github.com/MarkdaleMGMT/FullDeployment/wiki/nginx-setup)
