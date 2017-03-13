Welcome to the asyncvoter-slack-command wiki!

Currently, the application is deployed on droplet in Digital Ocean inside docker containers managed by Dokku.

Dokku provides a CLI interface to manage your own PaaS like so

`ssh dokku@174.138.75.159`

# Authorizing someone to manage and deploy applications in dokku

This can be done by registering an ssh public key in dokku by a sysadmin of the droplet in Digital Ocean. 

`cat ~/.ssh/id_rsa.pub | ssh dokku@174.138.75.159 ssh-keys:add USER_NAME`

See: 
- http://dokku.viewdocs.io/dokku/deployment/user-management/

# Deploying to production

As in [Heroku](https://www.heroku.com/), it just needed to `push` changes to a remote server.

1. Clone the repo. `git clone git@github.com:AgileVentures/asyncvoter-slack-command.git`
2. Change directory. `cd asyncvoter-slack-command`
3. Add a remote server to deploy. `git remote add dokku dokku@174.138.75.159:asyncvoter`
4. Deploy master branch to the remote server. `git push dokku master`

See
- http://dokku.viewdocs.io/dokku/deployment/application-deployment/

# References

- [Digital Ocean](https://www.digitalocean.com/)
- [Dokku](https://github.com/dokku/dokku)
- [dokku-redis](https://github.com/dokku/dokku-redis)
- [dokku-letsencrypt](https://github.com/dokku/dokku-letsencrypt)
- [Docker](https://www.docker.com/)
- [Dot TK](http://www.dot.tk/)
- [Let’s Encrypt](https://letsencrypt.org/)