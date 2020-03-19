We will now deploy the frontend react app

#### 1. Deploy the react app by executing the following command. It will take a while for this script to finish as it will be building the production build of the react app.

```
sh setupFrontendApp.sh frontend-app
```
The script will ask for some input again. Refer below for notes
<details>
<summary>Credential Input Help</summary>
<br>

The table is in the order the credential asked from the script. 

\# | Credential | Notes |
--- | --- | ---
1   |serverIP| Type Yes or Y to use default ip address or type No or N to use a manual one
2   |http| Type Yes

</details>

Your terminal should look like this at the end:

```
Website up at [ip-address]
```

---

**[OPTIONAL STEP]** 

Sometimes, when the frontend-app repo does not use the config.js file (found under frontend-app/src/) for API calls, the frontend-app deployed will not run accordingly.

This is because the frontend-app may have a hardcoded IP address when creating react pages/components.

As such, you can run the following script to change all the hardcoded IP address in the react files. It will prompt if you want to use the server's IP address. Select **Yes**

```
node consistentIP.js frontend-app/src/
```

Then run the setup script again to make sure that the new changes are recognized by NGINX

```
sh setupFrontendApp.sh frontend-app
```

---

[Optional Next Step:  7.SSL Domain Setup](https://github.com/MarkdaleMGMT/FullDeployment/wiki/SSL-and-Domain-Setup)