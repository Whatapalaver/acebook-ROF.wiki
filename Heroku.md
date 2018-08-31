Heroku
------
[Heroku](https://devcenter.heroku.com/start) is a cloud platform that we can use to host our web apps.
It is based on a PostgresSQL database.

- Sign up for an Heroku account 
   
_Instructions to add heroku to an exiting project:_
- `git remote add heroku https://git.heroku.com/name-of-your-project.git`
- `git push heroku master` (this will ask you for all your login details)

Your database migration instructions are not built by default so you need to run the following instruction from your command line:

- `heroku run rake db:migrate`

You can now open your app with the following command:
- `heroku open`

