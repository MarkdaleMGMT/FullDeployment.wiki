Navigate to the correct folder
```
cd ~/FullDeployment
```

To switch branches, run the following script.
```
sh changeBranch.sh [repo-name] [repo-branch]
```

---
For example, if you want to change the the frontend-app repo branch to feature_transactionHistory:

```
sh changeBranch.sh frontend-app develop
```

Run the following script to restart the app. [Reference](https://github.com/MarkdaleMGMT/fulldeployment/wiki/frontendapp-setup)

```
sh setupFrontendApp.sh frontend-app
```