We'll now deploy the frontend server.

#### 1. Simply run the following command. Similar to the backend server setup, it will ask you for MySQL credential and information.

```
 sh setupFrontendServer.sh frontend-server
```
<details>
<summary>Credential Input Help</summary>
<br>
The table is in the order the credential asked from the script. 

\# | Credential | Notes |
--- | --- | ---
1   |DB_USER| Your mysql user. We specified **app**
1.1 |IP Address| Type Yes to use your servers ip address
2   |DB_PASS| Password for the DB_USER
3   |DB_DATABASE | Type **live**
4   |GMAIL| The email used for sign up verification, etc
5   |GMAIL_PASS| Password for email above
6   |DOMAIN| The IP or Domain of the hosted app. Format it as 'https://domain.com' or 'http://<<IP address>>'

</details>

Like the backend server setup, there may be an error sign at the beginning but there is nothing to worry as the script is attempting to delete the old frontend server if it existed
![alt text](https://github.com/MarkdaleMGMT/FullDeployment/blob/master/Tutorial_Pictures/frontenderror.png "Frontend Running")


Your terminal should show 3 applications running on pm2
![alt text](https://github.com/MarkdaleMGMT/FullDeployment/blob/master/Tutorial_Pictures/frontendlive.png "Frontend Running")

[Next Step: 6. FrontendApp Setup](https://github.com/MarkdaleMGMT/fulldeployment/wiki/frontendapp-setup)
