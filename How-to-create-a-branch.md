After you created the issue, if this is a feature or a hotfix (any urgent bug or trivial corrections that we need to push directly to master), you need to create a branch. 

For that, here is the instructions:

1. Navigate to the code inside the github repository: 
![Repository > Code](https://i.imgur.com/oSCjKDW.png)

2. Select the branch from which your branch will derive. This will create a fresh copy of the original branch on which you will work in isolation from other tasks currently worked on. 

As a rule of thumb, select `master` if the issue is an urgent bug or a trivial correction that need to be pushed to master, select `staging` otherwise. Check the tags of the issue to get those informations.

![Select the branch](https://i.imgur.com/V1X31GD.png)

3. Once you selected (checked out) the staging branch, type the name of the new branch in the `find or create a branch` field. Use the name of the issue, in small caps, hyphenated (so if the name is "Add benefits terms into legals pages", use `add-benefits-terms-into-legals-pages`). Don't hesitate to edit the name of the issue if it's too long.

4. Voila. The branch should appear in Github Desktop. 

**Don't forget to reference the issue in your commit message! If you created a new legal page for benefits for issue #22, use `Add a new legal page for benefit #22`**