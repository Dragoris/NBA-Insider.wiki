Write your useful commands for git hub here:

* check status of tracked files
`git status`

### push a commit workflow
* add files to a commit
`git add <file1 file2>`
* save commit with all staged changes with (-a) and give message with (-m)
`git commit -am "commit message"`
* push changes to remote branch
`git push`
* pull request if working on a different branch
`git request-pull <branch name> <master branch>`

### Branch stuff
* show branch list and current branch
`git branch`
* create branch
`git branch <branch name>`
* switch working branch with (-b) you switch to the newly created branch
`git checkout -b <branch name>`
delete 

### Reset stuff
* hard rebase to delete all changes
`git reset --hard`
Stack overflow help on undo:
https://stackoverflow.com/questions/927358/how-do-i-undo-the-most-recent-local-commits-in-git