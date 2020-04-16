### Introduction

The following guide assumes that you have already set up a server using the full deployment guide. The purpose of this guide is to give a walkthrough on how one would update the server such that the server is using the latest updates on the respective branches for transaction-methods, frontend-server, and frontend-app.

We will be using a dummy server (i.e 165.227.35.11) that has already been set up with the full deployment guide. On this server; transaction-methods, frontend-server, and frontend-app are all on their respective develop branch. However, ever since we deployed it with the full deployment guide, the developed branches have changed and so we want our server to show those changes.






### Concluding Remarks

In our example, we showed how to update the server to show the newest changes in the development branch. There could be cases where only one repo needs to be updated. For example, the developed branch on transaction-methods needs to be updated but there are no changes to the frontend-server or frontend-app develop branch. In this case, you would only need to follow the example on how to update the transaction-methods folder. You don't need to update the other folders (i.e frontend-server or frontend-app) since there have been no new changes.

### Troubleshooting

In the case that something fails in the process (there was a conflict), you can refer to changing branches. This will effectively server as a soft reboot for that folder.