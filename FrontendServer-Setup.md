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
1   |host| Type Yes or Y to use default ip address or type No or N to use a manual one
1.1 |http| Type No
2   |user| Type the user you set up in mysql setup. We recommended **app**
3   |password | Type the password for the user above
4   |database| Type **live**
</details>

Like the backend server setup, there may be an error sign at the beginning but there is nothing to worry as the script is attempting to delete the old frontend server if it existed
![alt text](https://github.com/MarkdaleMGMT/FullDeployment/blob/master/Tutorial_Pictures/frontenderror.png "Frontend Running")


Your terminal should show 3 applications running on pm2
![alt text](https://github.com/MarkdaleMGMT/FullDeployment/blob/master/Tutorial_Pictures/frontendlive.png "Frontend Running")

[Next Step: 6. FrontendApp Setup](https://github.com/MarkdaleMGMT/fulldeployment/wiki/frontendapp-setup)
