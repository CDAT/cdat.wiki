## Develop code using GIT
### Any new feature / bug fix should be addressed in a topic branch. To create a topic branch do:
> git fetch origin --prune

> git checkout master

> git reset --hard origin/master
> git checkout -b bug_number_some_short_description 
> <Make changes, add new files> 
> git add <new file1> <new file2> <old file1>
> <Commit your changes>

### And when ready do:
##### git checkout your_branch_name <if not on the branch already>
##### git push origin HEAD

### Also merge the branch to next for nightly testing:
##### git fetch origin --prune
##### git checkout next
##### git reset --hard origin/next
##### git merge --no-ff origin/your_branch_name
##### git push origin HEAD