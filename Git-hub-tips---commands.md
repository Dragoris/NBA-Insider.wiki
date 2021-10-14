Write your useful commands for git hub here:

* check status of tracked files

`git status`

**TIP:** use `git pull` to make sure you have the latest code before you go believing that git status is not lying to you.

### commit stuff
* add files to a commit

`git add <file1 file2>`

* save commit with all staged changes with (-a) and give message with (-m)

`git commit -am "commit message"`
* push changes to remote branch (use --set-upstream if you created the branch locally)

`git push --set-upstream origin <branch name>`
`git push`

* pull request if working on a different branch
`git request-pull <branch name> <master branch>`
* amend previous commit
`git commit --amend`
* Stash the changes in a dirty working directory away
`git stash`
* Add in the last stashed changes

`git stash pop` `git stash pop <commit id>`
### Branch stuff
* show branch list and current branch

`git branch`

* create branch

`git branch <branch name>`

* switch working branch with (-b) you switch to the newly created branch

`git checkout -b <branch name>`

* delete local branch

`git branch -D <local branch name>`

* delete remote branch

`git push origin --delete <remote branch name>`

### Reset stuff
* hard rebase to delete all changes
`git reset --hard`
Stack overflow help on undo:
https://stackoverflow.com/questions/927358/how-do-i-undo-the-most-recent-local-commits-in-git

### git pull remote branch to local
`git pull` to update to remote tip
`git branch -a` Show all remote branches
`git checkout -t <path to remote branch>`

### Merge stuff
* abort a merge
`git merge --abort` (use this if you don't care about the local changes and just git a 'git pull' and have new changes in the remote branch)