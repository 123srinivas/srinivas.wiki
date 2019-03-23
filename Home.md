# ## ### *** 1. 
***
**Welcome to the srinivas wiki!


Configure Git for the first time\n
git config --global user.name "Srinivas Kondaveeti"
git config --global user.email "srkondav@cisco.com"
Working with your repository
I just want to clone this repository
If you want to simply clone this empty repository then run this command in your terminal.
git clone https://srkondav@gitscm.cisco.com/scm/gis/gis_host_provision.git
My code is ready to be pushed
If you already have code ready to be pushed to this repository then run this in your terminal.
cd existing-project
git init
git add --all
git commit -m "Initial Commit"
git remote add origin https://srkondav@gitscm.cisco.com/scm/gis/gis_host_provision.git
git push -u origin master
My code is already tracked by Git
If your code is already tracked by Git then set this repository as your "origin" to push to.
cd existing-project
git remote set-url origin https://srkondav@gitscm.cisco.com/scm/gis/gis_host_provision.git