[Back to Overview](https://github.com/biggora/caminte/wiki)

_This page describes the source in the repository._

## Tests

The unit and the security suites need no database:

    $ npm test

The SQLite suite needs no server either:

    $ npm run test:sqlite

The integration suites need the servers of `docker-compose.yml` of the
repository, on ports of their own:

    $ npm run docker:up              # docker compose up -d --wait
    $ npm run docker:test:mysql      # one suite per driver
    $ npm run docker:test:postgres
    $ npm run docker:test:mongo
    $ npm run docker:down

There are `docker:test:<driver>` scripts for mysql, mariadb, postgres,
mongo, mongoose, redis, neo4j, arango, couchdb, cassandra, firebird,
rethinkdb and couchbase. Couchbase needs one step more after `docker:up`:

    $ npm run docker:couchbase:init

A suite that runs right after `docker:up` can lose a connection: some
servers are still starting when their healthcheck passes once. Wait for
them to answer first:

    $ node docker/wait-ready.js mysql firebird couchdb couchbase

Working on the repository needs Node.js 20.19 or newer. The details are
in [CONTRIBUTING.md](https://github.com/biggora/caminte/blob/master/CONTRIBUTING.md)
and in the README of the repository.
