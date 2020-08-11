# To install and run
1. Install [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) on Terminal
2. [Sign up](https://signup.heroku.com) for a free Heroku account
3. Install [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli#download-and-install) on your Terminal
4. `cd` to the location where you want to put the TM web app folder
5. `git clone [https://github.com/bafolts/terraforming-mars.git](https://github.com/bafolts/terraforming-mars.git)`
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

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/55aba742-cd77-41cc-b580-7ef548de1003/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/55aba742-cd77-41cc-b580-7ef548de1003/Untitled.png)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6d1a9642-65c2-4ee7-8562-5596aabf299a/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6d1a9642-65c2-4ee7-8562-5596aabf299a/Untitled.png)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e1aab080-8e87-4148-a031-4cf56e7636fb/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e1aab080-8e87-4148-a031-4cf56e7636fb/Untitled.png)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/731524d7-b069-41aa-baba-44871bd5bbdc/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/731524d7-b069-41aa-baba-44871bd5bbdc/Untitled.png)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8a735638-aed2-4447-9a28-312a121924a7/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8a735638-aed2-4447-9a28-312a121924a7/Untitled.png)