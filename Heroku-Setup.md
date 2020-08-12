# To install and run
1. Install [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) on Terminal
2. [Sign up](https://signup.heroku.com) for a free Heroku account
3. Install [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli#download-and-install) on your Terminal
4. `cd` to the location where you want to put the TM web app folder
5. `git clone https://github.com/bafolts/terraforming-mars.git`
6. `cd terraforming-mars`
7. `heroku login`
8. Enter your Heroku credentials
9. `heroku create [app name]` ([app name] is whatever you want to call your server. The server will eventually be [app name].herokuapp.com.)
10. `git push heroku master`

# To update
1. `cd` to the inside of terraforming-mars folder
2. `git pull`
3. `git push heroku master`

# To set up a database for game seeds
The free Heroku server falls asleep after 20-30 minutes of inactivity. You can set up a database to contain seeds from previously played games. Without setting this up, the seeds will be wiped after Heroku server goes to sleep. This instruction is from 13and3.

1. Go to your [Heroku dashboard](https://dashboard.heroku.com/apps)
2. Click on your TM server app
3. Configure Add-ons 
4. In the add-ons search box, type "Heroku Postgres" and select it. Plan name: [Hobby Dev - Free]. Provision to add it to the server.
5. Go to Settings
6. Reveal Config Vars
7. Copy the text `postgres://...` from the text field next to DATABASE_URL to the one below next to POSTGRES_HOST.

# Screenshots:

![https://imgur.com/a/zKJgNHO](https://imgur.com/a/zKJgNHO)