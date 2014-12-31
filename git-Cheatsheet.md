# The git Cheatsheet
will help with various things you have to do to do things well! :+1:

***

### Merging master into a feature branch
1. Make sure your local changes are committed, gotten rid of, or stashed
2. **git checkout master**
3. **git pull**
4. **git checkout my-feature-branch**
5. **git merge master**
6. Your default text editor you've chosen for git will open with a standard commit message. This message is fine so just save and close the editor.
7. All the changes from master will be applied to your feature branch. If a conflict occurs, you will be told so. Stay in the branch and bring up the conflicting files in your fav text editor and keep the good parts. Then commit again.

### Creating a new branch for an issue you're working on
1. **git checkout -b my-feature-branch**

### Pushing a local branch to the remote repo
1. **git push -u origin my-feature-branch**
2. Any subsequent pushes can just be done with **git push** or **git push origin my-feature-branch** as long as you used the -u flag the first time