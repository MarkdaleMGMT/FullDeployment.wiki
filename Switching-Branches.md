When you want to switch branch, run the following script.
```
sh changeBranch.sh [repo-name] [repo-branch]
```

---
For example, if you want to change the the frontend-app repo branch to feature_transactionHistory:

```
sh changeBranch.sh frontend-app feature_transctionHistory
```

Make sure you run the right setup script again to see the changes. It will ask you the same credentials as before when you set it up the first time. [Reference](https://github.com/MarkdaleMGMT/fulldeployment/wiki/frontendapp-setup)

```
sh setupFrontendApp.sh frontend-app
```