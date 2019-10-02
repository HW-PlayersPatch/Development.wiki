We don't use any fancy git workflow for 2.3 (no git-flow or anything like that).

As there's so few of us and the project is small, it's enough to take the 'naive' approach to git(hub) collaboration:

1. `clone` the repo if you haven't yet
2. make a new branch using `git checkout -b <your_branch_name>`
    1. try to make the branch name descriptive
    2. try to keep the amount of work done in a branch localized to a single fix, update, or request
3. implement any changes!
4. after you're happy with a change, add it with `git add <file_name>`
    1. if you want to add every changed file, use `git add -A`
5. commit the file to your branch with `git commit -m "<commit message>"
    1. keep commit messages descriptive of the changes made!
    2. how often you commit to your branch is up to you
    3. how often you push your branch to its remote counterpart is also up to you
5. push any committed changes on your local branch to remote as often as you need with `git push`
    1. the first time you want to push to remote (also called pushing upstream), the command is `git push origin <remote_branch_name>`
    2. keep the remote and local branch names the same to save yourself headaches!
6. when your fix/change/whatever is completed and pushed to the remote branch, make a pull request
    1. the `base` branch should be the next `Build` branch (as of writing, that's `Build11`)
    2. request a review from whoever is relevant (usually Novaras (Fear) or Cloaked)
7. if all is well, your changes will be pulled into the build branch - success!
    1. it may be that the reviewer requests changes to be made - just follow the normal `change -> add -> commit -> push` flow and these will become visible to the reviewer in the PR
8. after a branch is pulled into the build branch, it will be deleted
    1. its generally a good idea to delete your local branch also, or you'll end up with a bunch of old branches with no remotes

There's a lot to take in, but just be cool and take it step by step. Ask if you need help (or google it!).

Note:
Its a good idea to squash a feature branch into the dev branch. But do not squash dev into master, just merge all commits from dev into master.