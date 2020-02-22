The following steps will deploy the backend and frontend servers on ports 3000 and 3001 respectively.

#### 1. Before we deploy the backend server, we need to set the ecosystem.config file with the appropriate credentials. If you're stuck refer to the dropdown below for some notes on the credentials

```
sh setupBackendEcosystem.sh transaction-methods
```

<details>
<summary>Credential Input Help</summary>
<br>
The table is in the order the credential asked from the script. 

\# | Credential | Notes |
--- | --- | ---
1   | DB_USER | This is the user you setup in the mysql install. We recommended that you put **app**
2   | DB_HOST | Type Y or Yes to use you server's ip address or type N or No to enter a manual one
3    | DB_PASS | Your password for DB_USER
4    | DB_DATABASE | Type **live**
5    | INVESTMENT_ACNT | Type **investment_user**
6    | RAKE_ACNT | Type **rake_user**
7    | FX_ACNT | Type **fx_user**
8    | FAUCET_ACNT | Type **faucet_user**
9    | WITHDRAWAL_FEES_ACNT | Type **withdrawal_user**
10    | ADMIN_USER | Type **admin**
11    | EMAIL_SENDER | This is the email from which users will receive notifications. Enter the email address in the following format **'Sender Name <<example@domain.com>>'**
12   | DB_BACKUP_EMAIL | The email address which will receive db backups
13   | GMAIL | The gmail address
14   | GMAIL_PASS | The gmail password


The following BTC and Clam inputs, you can leave empty unless you know them
</details>

#### 2. Next, deploy the server by using the following command
```
sh setupBackendServer.sh transaction-methods
```
Note, when you first run this command, you may see an error sign from the terminal. There is nothing to be concerned as the script was attempting to delete the servers if they existed.

![alt text](https://github.com/MarkdaleMGMT/FullDeployment/blob/master/Tutorial_Pictures/backenderror.png "Backend Error")

What you should be looking for is the load_config and server up on pm2 at the end of the terminal screen
![alt text](https://github.com/MarkdaleMGMT/FullDeployment/blob/master/Tutorial_Pictures/backendlive.png "Backend Running")

#### Also note
```
pm2 start ecosystem.config.js
```

[Next Step: 5. FrontendServer Setup](https://github.com/MarkdaleMGMT/fulldeployment/wiki/frontendserver-setup)
