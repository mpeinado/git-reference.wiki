Git commands that I use often. 

## Clone / Checkout 
git clone git@github.com:mpeinado/git-reference.git {GitReference}

{GitReference} - directory where the code goes into


## Status
git status - shows files that have changed or added 

git config --get remote.origin.url - determine the url of your local  branch 

git remote show origin - pulls more details on the repo you are working on e.g. branches, urls

## Looking at Diffs
git diff-tree --no-commit-id --name-only -r {revision} - show changed files for a given revision
git difftool {revision} Content/Scripts/Portal/Portal.js - look at file changes for a given revision 
git difftool -y - Do not prompt before launching a diff tool.

## Revert Local Changes 
git chckout replaces changes in your working tree with the latest content in HEAD. Changes already added to the Index, as well as new files, will be kept. 

git checkout {filename} - replace changes to {filename}

git checkout . - replace all local changes


git fetch origin 
git reset --hard origin/master 
The two lines above will drop all local changes **and commits** and fetch the latest history from the server. 


## Add
git add {filename} - adds {filename} to Index/staging area 

git add . - adds all files to staging area 

## Commit
git commit -m "My commit message"

The file(s) are commited to the HEAD, but not in the remote repo yet. 

## Push 
git push - will commit/push to the server 

git push origin {branchname} - push changes to branch on repo

## Branching 
master branch is the default branch when a repo is created 

###
git branch -a - will show branches on machine 

### Create branch and switch to it 
git checkout -b {branchname}

### Switch 
git checkout master - switch back to master 

### Push Branch to repo
git push origin {branchname} 
git push origin master 

### RenameBranch 
1. Rename your local branch.
If you are on the branch you want to rename:
git branch -m {new-name}

If you are on a different branch:
git branch -m {old-name} {new-name}

2. Delete the old-name remote branch and push the new-name local branch.
git push origin :{old-name} {new-name}

3. Reset the upstream branch for the new-name local branch.
git push origin -u {new-name}

### Delete Branch 
git branch -d {branchname}


## Update 
git pull - update local repo with newest commit 

git pull origin {branchname} - pull/update branch

## Merge 
git merge {branchname} - merge 

## Cherry-Pick
git cherry-pick -m 1 160ad9143661cf88dd7a0c6e3b567f429f549994

### Solving conflicts 
Solve conflicts manually and the add files. Git will mark the files that have conflicts.  
git add {filename}

### Viewing changes before merging 
git diff {sourcebranch} {targetbranch}

## Revert Merge 
git revert -m l {commitID} - revert merge a specific commit 

## Reset branch 
Reset branch to match the remote branch

git fetch origin 

git reset --hard origin/{branchname}

### Clean 
git clean -d -f - Remove untracked directories in addition to untracked files

## Log 
git log - view repo history 

git log --author=marco - view commits by marco 

git log --name-status - only see files that have changed 

git log --pretty=oneline - compressed log where one commit is one line 

gitk {fileName} - use gitk to view the log on a file


## Fork 
Forking is a clone on the GitHub server side 
You can't directly push back 

## Branch or Fork - [Reference ](https://confluence.atlassian.com/bitbucket/branch-or-fork-your-repository-221450630.html) 
Branching and forking provide two way of diverging from the main code line.

A branch remains part of the original repository. A code branch knows about the trunk (original code base) it originated from. 

Fork is another way of saying clone or copy. Unlike a branch, a fork is independent from the original repo. If the original repo is deleted, the fork remains. If you fork a repo, you get the repo and all of its branches. 

### Fork works well in situations where, as a repo admin:
* You don't want to manage user access on your repo 
* You want fine-grain control over merging 
* You want to discard experiments and changes easily


### Branching is recommended for development teams 
* Team of programmers who trust each other and are in close communication 
* Development team has write access to the repo 
* You have a rapid iteration cycle 

## Pull Request 
**@TODO**

## Create a new git repository 
git init 


## Git Workflow 
working directory - holds the actual files 
Index - acts as staging area 
HEAD - point to last commit made 

## Changing a commit message
git commit --amend
enter the new comment
type ':q'

## Stashing your work
git stash 

switch branches 

git stash list - see your stashes 

git stash apply - apply the stash that you just stashed 

git stash apply stash@{2} - apply one of the older stashes 

git stash clear - delete all stashes 

## Cleaning your working directory 
git clean -help 

git clean -d -n - do a dry run to see what will be removed

git clean -f -d - removes any files and its sub directories  

## Tagging
Tags are recommended for releases 
git tag 1.0.0 1b2c3e4f5h - 1b2c3e4f5h is the first 10 digits of the commit id that you want to reference 

@TODO 
http://nvie.com/posts/a-successful-git-branching-model/

## Push an existing folder
cd existing_folder

git init

git remote add origin https://gitrepo.git

git add .

git commit -m "Initial commit"

git push -u origin master
