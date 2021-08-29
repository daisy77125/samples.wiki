# Setup for Local Repo

`git init` or `git clone <remote-repo-url>`  // a local repo will be created as a result  
`git config user.name "Jane Doe"`  // for just one repo; add `--global` flag to set as default config  
`git config user.email "jane.doe@example.com"`  // for just one repo; add `--global` flag to set as default config  
`git config --list`

`git status`

<br/><br/><br/><br/><br/>

# View Commit History

`git log [--oneline]`  

<br/><br/><br/><br/><br/>

# Undo things
## Checkout
`git checkout <commit-id>`  
`git checkout <branch-name>`  

## Revert
`git revert <commit-id>`  

## Reset
`git reset <commit-id> [--hard]`  

<br/><br/><br/><br/><br/>

# Branching
## Create a new branch but remains on the current branch
`git branch <branch-name>`  

## Create a new branch and checkout to it
`git checkout -b <branch-name>`  

<br/><br/><br/><br/><br/>

# Alias for Remote Repo
A remote repo is identified by url, i.e., `<remote-repo-url>`  
  
To manually rename <remote-repo-url> as **origin**:  
`git remote add origin <repo-url>`

To check what is the `<remote-repo-url>` for the current local repo:  
`git remote -v`  
Below is a sample outcome:  
`origin	<remote-repo-url> (fetch)`  
`origin	<remote-repo-url> (push)`

<br/><br/><br/><br/><br/>

# Sync with Remote Repo
## Pull/Fetch from origin
`git fetch origin`  
`git merge origin/main` // merge origin/main branch into the current branch  
  
The previous 2 steps can be combined into: `git pull origin main`  
  
## Push to origin
`git push <remote-repo-url> main`  
`git push <remote-repo-url> feature-branch`
