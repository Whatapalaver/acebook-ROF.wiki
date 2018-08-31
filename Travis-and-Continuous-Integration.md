Continuous Integration
------
Continuous integration (CI) is a software development best practice. When using CI, all code that development teams produce is merged into a central repository, where an automated build can validate it. Validation means - running all the tests that you have defined within your project.

The idea is to identify bugs before the code changes are merged into a production branch and launched to unwitting users.

CI is only going to be as good as the tests you have written. If you have no tests, your build will pass!

Travis
-----
[Travis](https://travis-ci.org/) is an example of a tool that integrates with GitHub to support CI.
- signup for a Travis account
- link with Github and select a repo to run with Travis
- Travis will run its build checks every time there is a push to Github
- You can then automatically deploy to your production environment (Heroku for this project)  - refer back to the [Heroku wiki](https://github.com/Whatapalaver/acebook-ROF/wiki/Heroku)