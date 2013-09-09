## Developer info

Our projects use Git and GitHub wherever possible. If that's not your usual cup
of tea and you'd like to contribute, check out GitHub's
[very friendly introduction][git help] to Git. Then, for instructions specific
to contributing, see their [article on forking][forking].

If you're ready to go, pick which project you'd like to contribute to:

#Contribute to UV-CDAT

* <a href="https://github.com/UV-CDAT/uvcdat-devel">Code</a>
* <a href="https://github.com/UV-CDAT/uvcdat/issues">Issues</a>
* <a href="https://github.com/UV-CDAT/uvcdat/wiki">Wiki</a>

[git help]: https://help.github.com/articles/set-up-git
[forking]: https://help.github.com/articles/fork-a-repo

## Develop code using GIT

### 1) First of all create a clone of the master repo, where proven code is, and add a remote for the devel repo, where new code is tested.

    > git clone git://github.com/UV-CDAT/uvcdat.git source
    > cd source

If you are a developer with write permission:

    > git remote add devel git@github.com:UV-CDAT/uvcdat-devel.git

or if you are a regular user w/o write permission that just wants to test the latest goodies:

    > git remote add devel git://github.com/UV-CDAT/uvcdat-devel.git

After that keep going as follow:

    > git fetch --all
    > git submodule update --init

### 2) Any new feature / bug fix should be addressed in a topic branch or even better from your own topic fork. This topic will begin life as origin/master and end up being merged into devel/master (the old next).

#### To create a topic branch do:

    > git fetch origin --prune
    > git checkout master
    > git reset --hard origin/master
    > git checkout -b bug_number_some_short_description origin/master
    > <Make changes, add new files> 
    > git add 'new file1' 'new file2' 'old file1'
    > git commit -m "your_message"

### 3) When ready to share your change with the world do:

    > git checkout your_branch_name <if not on the branch already>
    > git push devel your_branch_name

### 4) Next merge the branch to devel for nightly testing:

    > git fetch devel --prune
    > git checkout -b devel-master devel/master (Only if you never checked out devel-master before)

or

    > git checkout devel-master (If you have checked out devel-master before)
    > git reset --hard devel/master
    > git merge --no-ff devel/your_branch_name   # devel could be your own fork here!
    > git push devel HEAD:master

### 5) If the dashboards turn up issues and you need to make additional changes, continue from your topic and merge back into devel.
 
    > git checkout -b your_branch_name devel/your_branch_name 
    > make changes
    > git commit -m "description of changes"
    > git push devel your_branch_name
    > go back to step 4

##Contribute to the [website](http://www.uvcdat.llnl.gov)

* <a href="https://github.com/aims-group/uvcdat-site">Code</a>
* <a href="https://github.com/aims-group/uvcdat-site/issues">Issues</a>
* <a href="http://aims.llnl.gov/wiki/">Wiki</a> 