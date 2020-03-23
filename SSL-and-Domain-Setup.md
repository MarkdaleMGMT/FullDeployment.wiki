This page assumes that you have done the previous steps of the Full Deployment guide, and intend to attach an SSL certificate and a domain name to the server. For this guide, we'll be trying to attach a domain that we have access to, **markdalefinancial.com** and the server that we are trying to configure, **165.227.35.11**

## GoDaddy DNS Settings
Before we try to set up the SSL and domain on our server, we need to make sure that some parameters are setup on GoDaddy. First, let's go to the **My Products** page on our GoDaddy account, and find the domain we want to configure. Since in this guide, we are trying to use **markdalefinancial.com**, we head over to the corresponding row below. and click on **DNS**
![My Product](https://i.imgur.com/lQplLNE.jpg)
In the DNS page, we only want to change one row from the Records list. Find the row with Type A and click the edit button on the right.
![Row](https://i.imgur.com/jjyi6qx.jpg)
Clicking the Edit button will open a text form for you to fill in. Make sure `Host=@`, `TTL=Custom`, `Seconds=600`, and `Points To=` you server IP. For this example, we set `Points To` to 165.227.35. Once you are done click save.
![Form](https://i.imgur.com/5BPW3sc.jpg)

**Warning:** Even though the new A row makes look correct, it may take a while for the GoDaddy system to fully register it. As such, you may need to wait around 30 mins to an hour for things to register. We can still continue with the next steps.

### If the steps above worked, continue with Server SSL Dependencies, if not follow steps right below:

#### When you can't change A
There could be situations when you are unable to change A (i.e the edit button does not appear for the row), when this happens you need to scroll down past the Records table and access the `forwarding` option. Edit and then click the top right bin icon to delete the forwarding option. Once that is done, try editing the `A` record row again to the desired IP address.
![Forwarding](https://i.imgur.com/CvcXzmZ.jpg)
Your Forwarding box should look like this before you continue on to the next step
![Empty Forwarding](https://i.imgur.com/hjnNPPu.jpg)

## Server SSL Dependencies
Once we have set everything up from GoDaddy, what's left is basically obtain an SSL on the server. So lets ssh into the server
```
ssh root@165.227.35.11
```
Since we assume that you have completed the previous steps of FullDeployment, you should have the FullDeployment repo on your server already. Let's go into it and ensure that you have the most recent branch of master:
```
cd FullDeployment
git pull
```
We will be obtaining a free SSL certificate using Let's Encrypt Cerbot that does most of the automation for us. Run the following command.
```
sh ssl/installCertbot.sh
```
Next, we need to change some firewall settings to allow for our SSL connections.
```
sh ssl/setupSSLFirewall.sh
```
## Server domain setup and obtaining ssl
Once we have installed all the dependencies and configured the firewall from the previous step, what's left is to simply configure the SSL and domain settings in our NGINX file. We can do this by running the following command with the domain that we want to set up:
```
sh ssl/setupDomain.sh markdalefinancial.com
```
You should get the following output:
![Form](https://i.imgur.com/6JajXZm.jpg)


The last step is obtaining the SSL certificate. When you run the following command below for the very first time, certbot will ask you to enter an email address and accept the terms and conditions. Once that is done, make sure you type 2 when it asks you if you want to redirect.
```
sh ssl/obtainSSL.sh markdalefinancial.com
```
![Form](https://i.imgur.com/Yja4Nai.jpg)


If all goes well, certbot should congratulate you and your domain should be set up with the SSL. 
![Congrats](https://i.imgur.com/JtDvnDM.jpg)
However, we are not done yet as we need to redeploy the frontend-app again. 

## Redeploy the frontend-app and frontend-server
We need to redeploy the frontend app again so that it uses https:// for API calls. Let's do this by running the following command. When it asks you to use the default IP address, choose no then set the domain. Be sure to select `https://. It'll ask you to write the domain name again, but this domain name value is what would be seen as the browser window label.
```
sh setupFrontendApp.sh frontend-app
```
![Form](https://i.imgur.com/8DUoSDW.jpg)

The last step is to redeploy the frontend-server again. We do this because when a user sign's up on the site, we need to set the domain used to redirect users in their verification email. Simply run the command below, and refer to the screenshot for the credential information.

```
sh setupFrontendServer.sh frontend-server
```
![Form](https://i.imgur.com/z9326J1.jpg)


Clear your caches, and you should be able to functionally use your new SSL certified website!

##

## Changing Domains
If you already have a domain setup from the previous steps and want to set up a new domain, simply repeat **Server domain setup and obtaining SSL** and **Redeploy the frontend-app** step with your new desired domain. The only difference is when you try to run, you will be prompted with a new option to reinstall or replace. Choose reinstall by typing 1 then enter. After that, the steps are the same
```
sh ssl/obtainSSL.sh [new domain]
```

![Restart](https://i.imgur.com/eDub6wO.jpg)

