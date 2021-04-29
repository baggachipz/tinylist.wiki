So, you want to run your own CouchDB instance for use with tinylist. That's great! There are a few things that you need to change from the default, out-of-the-box CouchDB 3.x install. Other defaults not discussed here should be considered "good enough" for your (initial) environment.

## Install ##

First, follow the instructions to [install CouchDB](https://docs.couchdb.org/en/stable/install/index.html) on your server.

Once this installation is complete, CouchDB will be running over http (not https) on port 5984 in "party mode". That means that any user can create databases, users, etc. This is obviously unacceptable if you intend to use it for production, but fine if you want to develop locally. The first step is to create an admin user which will "lock down" the database.

## Lock it down ##

Visit the admin web GUI at http://localhost:5984/_utils/ . Click the user icon, and then the "Create Server Admin" tab:
![Screen shot](https://github.com/baggachipz/tinylist/blob/master/screenshots/create-admin.png?raw=true)

Create a user name ("admin" is a nice admin name) and a secure password. If you're running locally, create an admin user with the name 'tinylist' and password 'password' if you don't want to adjust the environment variables.

## Configure the Node ##
Create the CouchDB single node instance:

![Screen shot](https://github.com/baggachipz/tinylist/blob/master/screenshots/configure-node.png?raw=true)

To complete node creation, enter the user name and password of your admin user. You can leave the other defaults:

![Screen shot](https://github.com/baggachipz/tinylist/blob/master/screenshots/configure-node-2.png?raw=true)

## Enable CORS ##
Even if you're developing locally, you'll be running running the db on a different port than the web server. That means that CouchDB requires you to enable Cross Origin Resource Sharing to allow the UI to connect to it. There's a special tab in the configuration section to do this. It's best to restrict CORS to only the domain/subdomain you will be using so that no ne'er-do-wells ever can hit your database directly:

![Screen shot](https://github.com/baggachipz/tinylist/blob/master/screenshots/enable-cors.png?raw=true)

## Allow anonymous database writing/reading ##
Starting with version 3 of CouchDB (and maddeningly undocumented), the `require_valid_user` flag sometimes defaults to `true`. This means that anonymous users cannot read from and write to databases. tinylist needs users to remain anonymous, so this setting needs to be changed in the `chttpd` section:

![Screen shot](https://github.com/baggachipz/tinylist/blob/master/screenshots/enable-anonymous.png?raw=true)

In the most recent versions, the "default security" parameter has been set to `admin_only`. That won't work here, we want anybody to be able to read from and write to their own database. We need to change that value to `everyone`:

![Screen shot](https://github.com/baggachipz/tinylist/blob/master/screenshots/default-security.png?raw=true)


## Anonymous users still cannot create or destroy databases! ##
Please note, even though this allows anonymous reading and writing of a database, the **creation** of these databases is still restricted to admins. In order to appease CouchDB, the [create-database.js server function](https://github.com/baggachipz/tinylist/blob/master/src/functions/create-database.js) exists. This allows the UI to call this endpoint, which will create the named database using the admin account. It is run on a web server (or in the case of the tinylist.app production install, as a 'serverless' Lambda function), and the endpoint of this service should be specified in the `CREATE_DB_URL` environment variable when compiling the web application. If you will be running this endpoint on your own web server, be sure to lock it down (via CORS) to only allow *your* web UI to call it; otherwise, it will be open to the world and somebody outside your system could create unlimited databases on the backend. That's bad, don't do that. If you're running the development server locally using `quasar dev`, that endpoint is configured and defaulted automatically in the `quasar.conf` file.

## Secure your production database with SSL ##
If you're running tinylist, you're probably interested in protecting your data and privacy; this necessitates the use of encryption during transport. I secured the production tinylist database using Let's Encrypt, and I recommend you do the same. I won't get into all the intricacies of SSL here, but using [Certbot](https://certbot.eff.org/) with [Let's Encrypt](https://letsencrypt.org/) will automatically create and update your certificate files on your machine's file system. It's up to you to then point CouchDB at those files to use when starting up. I followed the [suggestion here](https://serverfault.com/a/1032399/92031) to sym-link the most current certificate files so that CouchDB uses them on startup. This is only one recommendation on how to accomplish this, so do what you think is best. Besides setting those cert file locations, be sure to also "turn on" SSL:

![Screen shot](https://github.com/baggachipz/tinylist/blob/master/screenshots/configure-ssl.png?raw=true)

By default the SSL version runs on port 6984 and you should probably just keep it at that. At this point, only use that port for communication with the server. 

## Configure your environment variables ##
Before compiling and running tinylist, make sure to set these environment variables (if different from default):

* `CREATE_DB_URL` (default: NULL): The endpoint you will be running the `create-database.js` service on. if the `PROD` environment is not true, it will simply include the script and run it on the local server.
* `DB_URL` (default: 'http://localhost'): The base URL of the remote CouchDB instance.
* `DB_PORT` (default: 5984): The port the remote CouchDB instance is running on.
* `DB_USER` (default: 'tinylist'): Admin user name created in the steps above.
* `DB_PASS` (default: 'password'): Admin password created in the steps above.

## That's it! ##

All things considered, tinylist employs a relatively simple and standard CouchDB instance. With proper CORS and a secure admin password, it's locked down well against undesirable activity. Happy tinylisting!