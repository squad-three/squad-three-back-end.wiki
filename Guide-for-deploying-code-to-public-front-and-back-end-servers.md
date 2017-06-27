## Public Front End
## Deploy Changes To Public Front End

1. Start a terminal window.
2. cd into root directory of front end repository.
3. Merge any changes into master. You may have to switch default branches; ask Eric.
4. At the command line, run `grunt deploy` You will get a warning if you haven't committed all changes on both the dev and master branches.
5. Visit http://squad-three.github.io/squad-three-front.

## Deploy Changes To Public Back End

The public back end of our app is hosted on Heroku and can be seen at: https://enigmatic-beyond-36967.herokuapp.com/. Below are instructions on deploying changes from the master branch of the back-end repo to Heroku.

1. Start a terminal window.
2. cd into the directory you use for the back end repo
3. git checkout master
4. You will be pushing from the master branch, so make sure your local copy of master is up to date by running `git pull origin master`
5. At the command line, run: `git push heroku master`
6. Visit https://enigmatic-beyond-36967.herokuapp.com/ (you can also get here by typing `heroku open` at the command line in the root of your back-end directory
7. To see logs, visit https://dashboard.heroku.com/apps/enigmatic-beyond-36967/logs
8. To access the mongodb instance associated with your heroku instance, log into Heroku and at the dashboard click on mLab. This will bring you to a web console for the associated MongoDB instance. 
9. For other Heroku details, including how to set up a new Heroku instance for a Node.js app, visit: https://git.generalassemb.ly/lisawilliams/express-api-deployment-guide
