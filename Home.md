###Welcome to the UVCDAT wiki!

---

#### Support
**Email** uvcdat-support@llnl.gov
**Looking for help, have questions?** [Support Forum](http://askbot-uvcdat.llnl.gov)    
**Looking to report a bug or issue?** [Issues](https://github.com/UV-CDAT/uvcdat/issues)

---

#### For Developers
##### Clone
-------------------------------------------
git clone git@github.com:UV-CDAT/uvcdat.git

##### Setup developement enviroment
-------------------------------------------
cd uvcdat
scripts/setup_for_development.sh

##### Commit
-------------------------------------------
git fetch --all -p
git checkout master
git reset --hard origin/master
git checkout -b your_branch_name
** make changes here **
git commit
git push origin HEAD
** Now visit https://github.com/UV-CDAT/uvcdat to create a pull request **

#####Starting Points
* [Releases Roadmaps](https://github.com/UV-CDAT/uvcdat/wiki/Roadmap-to-Release)
* [What is actually built?](https://github.com/UV-CDAT/uvcdat/wiki/What-Is-Built)
* [UVCDAT GUI](https://github.com/UV-CDAT/uvcdat/wiki/UVCDAT-GUI-Tutorials)
* [Use Cases](https://github.com/UV-CDAT/uvcdat/wiki/Use-Cases)

---

#####Useful Information
* [System Requirements](https://github.com/UV-CDAT/uvcdat/wiki/System-Requirements)
* [Dashboard, Testing, and Validation](https://github.com/UV-CDAT/uvcdat/wiki/Testing)
* [Development](https://github.com/UV-CDAT/uvcdat/wiki/Development)
* [Adding new plots to UV-CDAT](https://github.com/UV-CDAT/uvcdat/wiki/Adding-new-plots-to-UVCDAT)
---