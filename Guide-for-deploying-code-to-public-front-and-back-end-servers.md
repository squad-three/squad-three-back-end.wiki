## Public Front End
(Instructions to come)

## Deploy Changes To Public Back End

The public back end of our app is hosted on Heroku and can be seen at: https://enigmatic-beyond-36967.herokuapp.com/. Below are instructions on deploying changes from the master branch of the back-end repo to Heroku.

1. Start a terminal window.
2. cd into the directory you use for the back end repo
3. git checkout master
4. You will be pushing from the master branch, so make sure your local copy of master is up to date by running `git pull origin master`
5. At the command line, run: `git push heroku master`
6. Visit https://enigmatic-beyond-36967.herokuapp.com/ (you can also get here by typing `heroku open` at the command line in the root of your back-end directory
7. To see logs, visit https://dashboard.heroku.com/apps/enigmatic-beyond-36967/logs
8. To see a psql terminal on your Heroku server, run `heroku pg:psql`
9. For other Heroku details, including how to set up a new Heroku instance for a Node.js app, visit: https://git.generalassemb.ly/lisawilliams/express-api-deployment-guide
