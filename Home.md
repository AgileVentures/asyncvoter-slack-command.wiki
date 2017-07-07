We have been able to run the application both on on a droplet in [Digital Ocean](https://www.digitalocean.com/) using [Docker](https://www.docker.com/) containers managed by [Dokku](https://github.com/dokku/dokku), and similarly on Azure.

| remote name              | remote URL                                                          |
|--------------------------|---------------------------------------------------------------------|
| azure-production         | dokku@agileventures.eastus.cloudapp.azure.com:asyncvoter-production |
| azure-staging            | dokku@agileventures.eastus.cloudapp.azure.com:asyncvoter-staging    |
| digital-ocean-production | dokku@agileventures.tk:asyncvoter                                   |
| digital-ocean-staging    | dokku@agileventures.tk:asyncvoter-staging                           |

Dokku provides a CLI interface to manage your own PaaS.

`ssh dokku@agileventures.eastus.cloudapp.azure.com help`

## Authorizing users (Digital Ocean)

This can be done by [registering an ssh public key in dokku](http://dokku.viewdocs.io/dokku/deployment/user-management/) by a sysadmin of the droplet in Digital Ocean. 

`cat ~/.ssh/id_rsa.pub | ssh dokku@agileventures.tk ssh-keys:add <public key username>`

Alternatively, if you only have `root` access

`cat ~/.ssh/id_rsa.pub | ssh root@agileventures.tk dokku ssh-keys:add <public key username>`

From now this user is authorized to run dokku commands using the registered public key

`ssh dokku@agileventures.tk help`


#### Authorizing Users (Azure)

`cat ~/Downloads/id_rsa.pub | ssh agileventures@agileventures.eastus.cloudapp.azure.com sudo dokku ssh-keys:add <public key username>`

See http://dokku.viewdocs.io/dokku/deployment/user-management/

## Deploying to the Cloud

As in Heroku, it just needed to [`push` changes to a remote server](http://dokku.viewdocs.io/dokku/deployment/application-deployment/).

### 1. Clone the repo.

`git clone git@github.com:AgileVentures/asyncvoter-slack-command.git`

### 2. Change directory.

`cd asyncvoter-slack-command`

### 3. Add a remote server to deploy.

`git remote add azure-staging dokku@agileventures.eastus.cloudapp.azure.com:asyncvoter-staging`

### 4. Deploy staging branch to the remote server.

`git push azure-staging staging:master`

## Setting up new apps

### 1. Create a new app using dokku CLI.

`ssh dokku@agileventures.eastus.cloudapp.azure.com apps:create <app>`

### 2. Setting and linking services. (i.e. [dokku-redis](https://github.com/dokku/dokku-redis))

`ssh dokku@agileventures.eastus.cloudapp.azure.com redis:create <service>`

`ssh dokku@agileventures.eastus.cloudapp.azure.com redis:link <service> <app>`

### 3. Generating SSL Certificates with [dokku-letsencrypt](https://github.com/dokku/dokku-letsencrypt)

`ssh dokku@agileventures.eastus.cloudapp.azure.com config:set --no-restart <app> DOKKU_LETSENCRYPT_EMAIL=<email>`

`ssh dokku@agileventures.eastus.cloudapp.azure.com letsencrypt <app>`

### 4. Export environment variables (Usually in a `.env` file)

`ssh dokku@agileventures.eastus.cloudapp.azure.com config:set <app> KEY1=VALUE2 KEY2=VALUE2`

See [env example](https://github.com/AgileVentures/asyncvoter-slack-command/blob/master/.env.example) but it will likely include:

```
CLIENT_ID='1234'
CLIENT_SECRET='1234'
VALIDATION_TOKEN='1234'
REDIS_URL='redis://localhost:6379'
```

You can get the correct REDIS_URL with the following command:

```
ssh dokku@agileventures.eastus.cloudapp.azure.com redis:info <redis-name>
```

In the info there should be a Dns key that has a value in the redis URL format.

The CLIENT_ID, CLIENT_SECRET and VALIDATION_TOKEN come from a Slack app that has a "slash command" integration.  Go to manage your Slack apps at a URL like this one: https://api.slack.com/apps and in your App Credentials section you will see something like the following:

![finding keys from slack app interface](https://www.dropbox.com/s/2wukghtnkhsb8ln/slack-app-credentials.png?dl=1)



### 5. Configure domain (Optional)

Manually register a new domain pointing to your  IP and set it into dokku

`ssh dokku@agileventures.eastus.cloudapp.azure.com domains:set <app> <domain>`

Related docs: http://dokku.viewdocs.io/dokku/configuration/domains/

-----

## Setting up a new Slack APP

1. create app

![](https://www.dropbox.com/s/2rtm9571ebcr1c9/Screenshot%202017-05-03%2016.51.43.png?dl=1)

2. add a slash command:

![](https://www.dropbox.com/s/ucv0n6f9lxm89v5/Screenshot%202017-03-22%2018.42.20.png?dl=1)

3. configure OAuth

![](https://www.dropbox.com/s/ib5xallebn5muu3/Screenshot%202017-04-27%2016.32.28.png?dl=1)

4. configure interactive messaging

![](https://www.dropbox.com/s/jygjwhlli2e3unc/Screenshot%202017-05-03%2016.55.53.png?dl=1)

5.  Then install the app in your slack team by navigating to the URL for the app and clicking install

## Summary

Configuration of the Slack slash command is somewhat unDRY.  There are three "Feature" settings on the Slack app that must match for things to work.  Here's the set up for our staging server

* Interactive messages: https://staging.asyncvoter.agileventures.org/actions
* Slash commands: https://staging.asyncvoter.agileventures.org/commands
* OAuth & Permissions: https://staging.asyncvoter.agileventures.org/oauth

And similarly for the production server:

* Interactive messages: https://production.asyncvoter.agileventures.org/actions
* Slash commands: https://production.asyncvoter.agileventures.org/commands
* OAuth & Permissions: https://production.asyncvoter.agileventures.org/oauth

## References

See links above marked 'Related docs:'

### Azure issues

* Wouldn't work until we had set up SSL and our own subdomain
* Now working at https://asyncvoter-staging.agileventures.org/
* Main block to us was probably failing to update the URL in the basic commands section of the Slack - you have to navigate down several levels to find it ...