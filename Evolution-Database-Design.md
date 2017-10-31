## [READ HERE](https://martinfowler.com/articles/evodb.html) ##
Every change in the db is constraint by 3 dimensions:
* Changing database schema
* Changing database data
* Changing access code

### Requirement ###
1. Migration tools
   * Create migrations scripts for db modifications ( forward and backward ). E.g. Workbench(MYSQL) work well for generating sql schema
   * Scripts for:
      * Generating test data
      * adapting access code
      * Eliminating test data