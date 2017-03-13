Welcome to the asyncvoter-slack-command wiki!

# Deploying to production

1. Clone the repo. `git clone git@github.com:AgileVentures/asyncvoter-slack-command.git`
2. Change directory. `cd asyncvoter-slack-command`
3. Add a remote server to deploy. `git remote add dokku dokku@174.138.75.159:asyncvoter`
4. Deploy master branch to the remote server. `git push dokku master`