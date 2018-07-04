## [READ HERE](https://martinfowler.com/articles/evodb.html) ##
Every change in the db is constraint by 3 dimensions:
* Changing database schema
* Changing database data
* Changing access code

### Requirement ###
1. Migration tools - All changes are made via code. In node, use [db-migrate](https://github.com/db-migrate/node-db-migrate)
   * Create migrations scripts for db modifications ( forward and backward ). E.g. Workbench(MYSQL) work well for generating sql schema
   * Scripts for:
      * Generating test data
      * adapting access code
      * Eliminating test data
2. An automate working environment. E.g Container like [docker](https://www.docker.com/) work well.
   * Must briing db instance(Mysql)
   * Optional: node
