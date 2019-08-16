Navigate to the correct folder
```
cd ~/FullDeployment
```

To switch branches, run the following script.
```
sh changeBranch.sh [repo-name] [repo-branch]
```

For example, if you want to change the the frontend-app repo branch to develop:

```
sh changeBranch.sh frontend-app develop
```

Your terminal should look like this at the end:

```
root@[ip-address]:~/FullDeployment# sh changeBranch.sh [repo] [branch]
No local changes to save
Switched to branch '[branch]'
Your branch is up to date with 'origin/[branch]'.
Already up to date.

```
-----

When you change branches or clone a new repo, you need to register the changes on the server by executing the appropriate setup scripts again.

If you changed the branch on the frontend-app repo, repeat the steps found on the setup page for [frontend-app](https://github.com/MarkdaleMGMT/FullDeployment/wiki/frontendapp-setup).

If you changed the branch on the frontend-server repo, repeat the steps found on the setup page for [frontend-server](https://github.com/MarkdaleMGMT/FullDeployment/wiki/frontendserver-setup).

If you changed the branch on the backend-server repo, repeat the steps found on the setup page for [backend-server](https://github.com/MarkdaleMGMT/FullDeployment/wiki/backend-setup).