Currently, the application is deployed on a droplet in [Digital Ocean](https://www.digitalocean.com/) using [Docker](https://www.docker.com/) containers managed by [Dokku](https://github.com/dokku/dokku).

Dokku provides a CLI interface to manage your own PaaS.

`ssh dokku@agileventures.tk help`

## Authorizing users

This can be done by [registering an ssh public key in dokku](http://dokku.viewdocs.io/dokku/deployment/user-management/) by a sysadmin of the droplet in Digital Ocean. 

`cat ~/.ssh/id_rsa.pub | ssh dokku@agileventures.tk ssh-keys:add <public key username>`

Alternatively, if you only have `root` access

`cat ~/.ssh/id_rsa.pub | ssh root@agileventures.tk dokku ssh-keys:add <public key username>`

From now this user is authorized to run dokku commands using the registered public key

`ssh dokku@agileventures.tk help`

## Deploying to production

As in Heroku, it just needed to [`push` changes to a remote server](http://dokku.viewdocs.io/dokku/deployment/application-deployment/).

### 1. Clone the repo.

`git clone git@github.com:AgileVentures/asyncvoter-slack-command.git`

### 2. Change directory.

`cd asyncvoter-slack-command`

### 3. Add a remote server to deploy.

`git remote add dokku dokku@agileventures.tk:asyncvoter`

### 4. Deploy master branch to the remote server.

`git push dokku master`

## Setting up new apps

### 1. Create a new app using dokku CLI.

`ssh dokku@agileventures.tk apps:create <app>`

### 2. Setting and linking services. (i.e. [dokku-redis](https://github.com/dokku/dokku-redis))

`ssh dokku@agileventures.tk redis:create <service>`

`ssh dokku@agileventures.tk redis:link <service> <app>`

### 3. Generating SSL Certificates with [dokku-letsencrypt](https://github.com/dokku/dokku-letsencrypt)

`ssh dokku@agileventures.tk config:set --no-restart <app> DOKKU_LETSENCRYPT_EMAIL=<email>`

`ssh dokku@agileventures.tk letsencrypt <app>`

### 4. Export environment variables (Usually in a `.env` file)

`ssh dokku@agileventures.tk config:set <app> KEY1=VALUE2 KEY2=VALUE2`

### 5. Configure domain (Optional)

Manually register a new domain at www.dot.tk pointing to your droplet's IP and set it into dokku

`ssh dokku@agileventures.tk domains:set <app> <domain>`