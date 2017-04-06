## Where to get git
  
Download cygwin.  Verify git is selected for install.  
  
Open a Windows command-line window.  Launch the "bash" shell.  Run git from the command line.  
  
## Tip Sheets
[GitHub](https://education.github.com/git-cheat-sheet-education.pdf) | Jan Krueger  [Front](https://jan-krueger.net/wordpress/wp-content/uploads/2007/09/git-cheat-sheet-v2-front.svg) -- [Back](https://jan-krueger.net/wordpress/wp-content/uploads/2007/09/git-cheat-sheet-v2-back.svg) | [githowto.com](https://githowto.com/)
  
## Initiate or clone repository
`git clone /path/to/repository`  
`git clone username@host:/path/to/repository`  
  
`git init`  (Initiate an empty repository)
  
## Add new or changes files to repository
`git add <filename>`  
`git add .`  
  
`git add -i`	(interfactive adding)  

`git status`  
  
## Commit changes to local repository  
`git commit -m "Commit message"`  
  
## Push changes to remote repository (push to master branch)  
`git push origin master`  
  
## Manually connect your repository to a remote server
`git remote add origin <server>`  


***

# Branching
## Add a new branch names "feature_x" and switch to it
`git checkout -b feature_x`  
  
## Switch back to master  
`git checkout master`  
  
## Delete the branch  
`git push origin --delete feature_x`    (Delete remote branch)  
`git branch -d feature_x`  (Delete local branch)
  
## Push branch to remote repostitory  
`git push origin <branch>`    
`git push <remote-name> <local-branch-name>:<remote-branch-name>`
  
## Replace an entire local branch with remote
`git reset --hard origin/<remote-branch>`  
  
***

# Update & Merge
## Updata local repository to the newest commit
`git pull`  
  
## Merge another branch into your active branch  (May require manual merge of files)
`git merge <branch>`  
  
## Mark files as merged
`git add <filename>  `
  
## Compare changes between branches
`git diff <source_branch> <target_branch>  `
  
***

# Tagging
## Create tags for software releases  (1b2eld63ff = first 10 characters of commid id)
`git tag 1.0.0 1b2eld63ff`  

***

# Log
## Study repository history
`git log`  
  
## See commmits of user
`git log --author=bob`  
  
## view a compressed log (each commit is one line)  
`git log --pretty=oneline`  
  
## ASCII tree art of all branches
`git log --graph --oneline --decorate --all`  
  
## See files that have changed
`git log --name-status`  
  
***

# Replace local changes
## Replace a single file
`git checkout -- <filename>`  
  
## Drop all local changes and commits, fetch the latest history and point to the local master branch
`git fetch origin`  
  
***  
  
# GIT Configuration

Identity:  
`git config --global user.name "Greg Gass"`  
`git config --global user.email Gregory_Gass@compaid.com`  
`git config --global push.default matching`  
  
Check Settings:  
`git config --list`  
