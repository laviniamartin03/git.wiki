Welcome to the git wiki!

# Git
## Things to remember and good practice
___
**Rule #1** - It is actually very hard to lose anything completely when using git... (so don't panic)
... however, it is very easy to get tangled up (so ask for help as soon as you think you might need it).
*If you start to get into a sticky situtation, the sooner you ask for help, the easier it'll be to fix.*
___
**Rule #2** - main/dev is sacred, don't mess with it... 
*If you accidentally start working on main or dev, stop and ask for help.* 
It should be straightforward to fix (again, the sooner you ask for help, the easier it will be). Once you're comfortable with the basics we'll add the commands you'll need to fix it into your repertoire.
___
**Rule #3** - new feature = new branch...
... and always start by pulling latest changes from remote before making a new branch. Also remember to use our naming conventions.
___
***Rule #4** - commit discrete chunks of work...
... with a useful message
___
## Starting to work with git
____
### Task 1 - local vs remote
- Make a devops repo
- Clone it to your local area
- [explain local/remote]
- Initialise a main branch in devops
- Pull main branch down to local
`git clone ___`
`cd [filepath]` 
`cd ..`
`git branch --list`
`git pull`
### Task 2 - git workflow
- [explain our git workflow, with colours]
- create a dev branch
- switch branches
- create a feature branch
`git checkout [branch]`
`git checkout -b [new branch name]`
### Task 3 - managing work locally
- Check status
- Create a file
- [explain staging, commits etc.]
- Add a file and view changes with git diff
`git status`
`git add [filename]` and `git add .`
`git diff`
### Task 4 - commiting changes
- Commit a file
- [note how to get out of vi]
- View previous commits
`git commit -m "[commit message]"`
`Esc` and `:wq`
### Task 4 - pushing changes
- Push changes
- Have a look in DevOps
- View past commits
`git push`
`git log`
___
### Task 5 - which of these can we do in Databricks?
- clone a repo
- create/change branches
- pull changes
- commit changes
___
### Further commands for later sessions
`git commit --amend`
`git stash` and `git stash pop`
(how to do a git reset)
`git rebase` (including preceding steps)







