Welcome to the tue wiki!

+ to add a folder within git repo

> git add folderName

+ to add all files 

> git add . 

+ to commit 

> git commit -m " message" 

+ to push, origin refers to remote repo, then followed by your local branch

> git push origin master

# working with remote branches

+ to see branches on remote repo

> git branch -r

+ to see branches on your local repo

> git branch -a

+ to checkout all branches on the remote 

> git fetch origin 

+ to checkout (download) a specific branch from remote 

> git checkout branch_name

+ if you do not have the branch in your local repo: first fetch from remote remote_branch to your local_branch (this will be created); then use checkout to bring from remote_branch to local_branch of the same name (preferably) 

> git fetch <remote> <rbranch>:<lbranch> 
> git checkout <lbranch>

+ push to a specific branch on the remote. current branch will be pushed to remote branch of same name.

> git push  <REMOTENAME> <BRANCHNAME> 