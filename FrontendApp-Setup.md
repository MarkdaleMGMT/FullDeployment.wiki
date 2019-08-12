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

Next Step 7. : [Unit Tests](https://github.com/MarkdaleMGMT/FullDeployment/wiki/Unit-Tests)