##  Checkout developers source tree
* Clone
``` 
git clone git@github.com:UV-CDAT/uvcdat.git
```

* Setup developement environment
```
cd uvcdat
scripts/setup_for_development.sh
```

* Commit
```
git fetch --all -p  
git checkout master  
git reset --hard origin/master  
git checkout -b your_branch_name  
```
* Add/Remove/Change and then Commit
```
git commit  
git push origin HEAD  
```
* Visit [UV-CDAT Github] (https://github.com/UV-CDAT/uvcdat/pulls) to create a pull request