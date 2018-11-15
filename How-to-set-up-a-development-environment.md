# Needed software

There are a couple things you will need:

- Database: [PostgreSQL](https://www.postgresql.org/)
- Compilers and languages:
  - [Go](https://golang.org/)
  - [Nodejs](https://nodejs.org/en/) with [Yarn](https://yarnpkg.com/en/) installed
- SMTP Server: Keycatd when run in dev mode automagically is configured to send mail to localhost:1025. I recommend to run a local debug smtp server like [Mailhog](https://github.com/mailhog/MailHog)

That is pretty much it. 

# Dev environment

You need to run two different processes to set up the development environment. The service process "keycatd" and the webapp process.

## Run keycatd

1. First we need to create a database named "keycat". By default keycatd will try to connect to localhost:5432 so make sure you grant access to it in the pg_hba.conf. Keycatd will use your username as default user in the postgresql connection with no password. Update eithes [keycatd.toml](https://github.com/keydotcat/keycatd/blob/master/keycatd.toml) or your postgresql configuration to grant access to keycatd.
2. Run your smtpd daemon
3. Clone this repo in your $GOPATH/src/github.com/keydotcat/keycatd 
4. Run `make dev`

## Run the webapp

1. Clone [github.com/keydotcat/web](https://github.com/keydotcat/web) and `cd` into it
2. Run `yarn install`
3. Run `yarn run dev:web`
4. Head to [http://localhost:9080](http://localhost:9080) and hack away!
