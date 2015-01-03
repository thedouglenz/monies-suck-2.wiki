# The git Cheatsheet
will help with various things you have to do to do things well! :+1:

***

### Merging master into a feature branch
When you're working on a feature branch and new changes are made on master, you will occasionally want to merge master --> my-feature-branch. 

1. Make sure any of your local changes are committed, stashed, or not being tracked because they aren't supposed to be committed
2. **git checkout master**
3. **git pull**
4. **git checkout my-feature-branch**
5. **git merge master**
6. Your default text editor you've chosen for git will open with a standard commit message. This message is fine so just save and close the editor.
7. All the changes from master will be applied to your feature branch. If a conflict occurs, you will be told so. Stay in the branch and bring up the conflicting files in your fav text editor and keep the good parts. Then commit again.

### Creating a new branch for an issue you're working on
If you start a new feature or change, create a branch for it. You usually want to branch of the latest node in master so do a **git pull** on master first and then use the following command:

1. **git checkout -b my-feature-branch**

### Pushing a local branch to the remote repo
Sometimes you will want to push what you've been working on from your local repo to the remote one either for a sense of comfort, to work on it from another machine or to impress your colleagues with what you've done so far.

1. **git push -u origin my-feature-branch**
2. Any subsequent pushes can just be done with **git push** or **git push origin my-feature-branch** as long as you used the -u flag the first time

### Deleting a local branch
Deleting a local branch is a fair thing to do once the branch has been merged into master. If you have local branches that, for instance, already went through a pull request and were merged, they probably were already deleted on the remote side so it makes sense to delete it locally. Also, if you failed completely at a task on your feature branch and want to blow it to smithereens, you may find yourself in a place in life where deleting a branch is the best solution.

1. To delete a local branch, **git branch -d my-feature-branch**
2. If it has not been fully merged into master, you'll get an error and instructions on how to delete the branch anyway. Fully merged branches won't error on delete.

### Resetting a file to its state when the last commit was made
Sometimes you want to recover the version of the file you started with since the last commit and throw away all your changes thus far.

1. **git checkout -- your_file**

### Making changes on someone else's branch
Other people will push their local branches to the remote repo with work they have done. If you get the OK from them, you can checkout their branch and make changes that help them. This is also good for two people collaborating on one new feature.

1. **git checkout other-persons-branch-name**
2. Make your change
3. **git add [necessary file 1] [necessary file 2] ... [ necessary file n]**
4. **git commit -m "Changed X and Y"**
5. **git push origin other-persons-branch-name** or just **git push**