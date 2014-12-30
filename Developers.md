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
** make changes here **  
```
git commit  
git push origin HEAD  
```
** Now visit https://github.com/UV-CDAT/uvcdat to create a pull request **  
