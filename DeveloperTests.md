UrMoAC is tested using the acceptance tests framework [TextTest](http://texttest.sourceforge.net/).

To run the tests

* Install [TextTest](http://texttest.sourceforge.net/)
* Export an executable jar to &lt;URMOAC&gt;\bin\UrMoAC.jar
* execute &lt;URMOAC&gt;\tests\runUrMoACTests.bat

To run [PostgreSQL](https://www.postgresql.org/) + [PostGIS](https://postgis.net/) tests you additionally have to

* build a local (at localhost) database named `urmoac_postgres_tests`
* add [PostGIS](https://postgis.net/) extensions (`CREATE EXTENSION postgis;`)
* add a user named `urmoactests` with `urmoactests` as password (`create user urmoactests with encrypted password 'urmoactests'`)
* give the user access to the database (`GRANT ALL PRIVILEGES ON DATABASE urmoac_postgres_tests TO urmoactests;`)
* execute &lt;URMOAC&gt;\tests\runUrMoACPostgresTests.bat



