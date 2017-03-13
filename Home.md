Welcome to the asyncvoter-slack-command wiki!

# Deploying to production

1. Clone the repo. `git clone git@github.com:AgileVentures/asyncvoter-slack-command.git`
2. Change directory. `cd asyncvoter-slack-command`
3. Add a remote server to deploy. `git remote add dokku dokku@174.138.75.159:asyncvoter`
4. Deploy master branch to the remote server. `git push dokku master`

# References

- [Digital Ocean](https://www.digitalocean.com/)
- [Dokku](https://github.com/dokku/dokku)
- [dokku-redis](https://github.com/dokku/dokku-redis)
- [dokku-letsencrypt](https://github.com/dokku/dokku-letsencrypt)
- [Docker](https://www.docker.com/)
- [Dot TK](http://www.dot.tk/)
- [Let’s Encrypt](https://letsencrypt.org/)