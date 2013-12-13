Deploying the website
=====================

Prerequisites
-------------
- Sign up for Heroku account ([signup page](https://api.heroku.com/signup))
- Existing QF/n collaborator adds you as a collaborator on Heroku
- Install Git
- Install Ruby
- Install Heroku gem: `gem install heroku`

Deploying the website
---------------------

Clone the repository

    git clone git@github.com:connamara/quickfixn.git

Navigate to the directory

    cd quickfixn

If deploying for the first time from this machine, login to Heroku and add your ssh credentials (run these commands verbatim):
   
    heroku auth:login
    heroku keys:add

Add the Heroku remote to your local repo
    
    git remote add heroku git@heroku.com:quickfixn.git

Push updates to the Heroku remote
    
    git push heroku master

(or if pushing a non-master branch, like a maintenance branch)

    git push heroku some_maintenance_branch:master

Check the website http://quickfixn.org

