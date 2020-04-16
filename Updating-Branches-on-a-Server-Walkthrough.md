### Introduction

The following guide assumes that you have already set up a server using the Full Deployment guide. The purpose of this guide is to give a walkthrough on how one would update the server such that the server is using the latest updates on the respective branches for transaction-methods, frontend-server, and frontend-app.

We will be using a dummy server that has already been set up with the Full Deployment guide. On this server; transaction-methods, frontend-server, and frontend-app are all on their respective develop branch. However, ever since we deployed it with the full deployment guide, the `develop` branches have changed and so we want our server to show those changes.

### Updating transaction-methods

The main script that we will be using is `updateRepo.sh`. This script basically goes into a respective folder and pull any new changes on that folder's branch. For example, when we run `sh updateRepo.sh transaction-methods` - this will go into the transaction-methods folder and pull all of the new changes on the branch that transaction-methods is currently in. As we mentioned before, our dummy server has the transaction-methods folder running on the development branch and we want to pull the new changes on that develop branch.

So let's execute the command to pull these changes

`sh updateRepo.sh transaction-methods`

Now, we want to restart our server (through Nginx) to administer the changes on the transaction-methods folder. We can do that by running the following command:

`sh restartServer.sh transaction-methods` 

### Updating frontend-server

The process of updating the frontend-server folder is very similar to updating the transaction-methods folder. We want to pull the changes then restart the server.

`sh updateRepo.sh frontend-server`

`sh restartServer.sh frontend-server` 

### Updating frontend-app

This process is a bit different from the previous two steps.

Want to pull the new changes

`sh updateRepo.sh frontend-app`

However, we run a different script to update the server. You may recognize this script when we first deployed the frontend-app. The script will prompt you with some familiar questions. If you don't have SSL or domain setup refer to [frontendApp setup page](https://github.com/MarkdaleMGMT/FullDeployment/wiki/frontendapp-setup), but if you do have SSL or domain setup refer to the [redeploy FrontendApp section from the SSL page](https://github.com/MarkdaleMGMT/FullDeployment/wiki/SSL-and-Domain-Setup#redeploy-the-frontend-app-and-frontend-server)  if you're confused on what to type for the prompts

`sh setupFrontendApp.sh frontend-app`

### Concluding Remarks

In our example, we showed how to update the server to show the newest changes in the development branch. There could be cases where only one repo needs to be updated. For example, the developed branch on transaction-methods needs to be updated but there are no changes to the frontend-server or frontend-app develop branch. In this case, you would only need to follow the example on how to update the transaction-methods folder. You don't need to update the other folders (i.e frontend-server or frontend-app) since there have been no new changes.

### Troubleshooting

There could be cases where attempting to update the branches causes a merge conflict. This happens when the current branch is not compatible with the new changes.