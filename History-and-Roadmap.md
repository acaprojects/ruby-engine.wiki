A quick overview of where we've been and our plans for the future


## ACA Control.net (2008 - 2012)

No official release. Was designed to support all the .NET supported languages, including IronRuby.

* Thread pool with queues and job stealing
* Language: .NET Framework and Silverlight

## ACA Control (2012 - 2014)

First commercial release. Proved the model and highlighted limitations of the then design

* Single reactor thread + thread pool
* Database: SQLServer, PostgreSQL or MySQL
* Authentication: LDAP
* Language: Ruby

![web console](https://cloud.githubusercontent.com/assets/368013/23350501/150b4d48-fd0f-11e6-889c-bae4b3496803.png)

![system list](https://cloud.githubusercontent.com/assets/368013/23350492/04e5fd1e-fd0f-11e6-89c1-d98541b97228.png)

ACA Control drivers would run on ACA Engine, however there was no direct data migration.

## ACA Engine v1 (2014 - 2018)

Re-architectured for performance and scalability.

* Reactor per CPU core + thread pool
* Database: Couchbase + ElasticSearch
* Authentication: [*any](https://github.com/omniauth/omniauth/wiki/List-of-Strategies)
* Language: Ruby and jRuby

### Initial Release 1.0

![live debug console](https://cloud.githubusercontent.com/assets/368013/23350514/2eb35d9e-fd0f-11e6-8151-c17944c6e0a4.png)

### Metrics and Triggers Release 1.5 (2016)

<img width="1372" alt="metrics tab" src="https://cloud.githubusercontent.com/assets/368013/23350552/75eae1f0-fd0f-11e6-8999-5985c76e1d96.png">

<img width="1248" alt="triggers" src="https://cloud.githubusercontent.com/assets/368013/23350590/b0b57d04-fd0f-11e6-894a-b54aa1eb3865.png">

Engine V1 and V2 are 100% compatible at both a driver and database level.

## ACA Engine v2 (2017 - 2024)

Current release. Improved reactors, database adaptors and more flexible multi-node scaling, among other features.

* Reactor per CPU core + first class [fibers](https://en.wikipedia.org/wiki/Fiber_(computer_science))
  * Thread pool remains only as a tool for drivers
* Database: Couchbase + ElasticSearch OR [Couchbase Lite Core](https://github.com/couchbase/couchbase-lite-core)
* Authentication: [*any](https://github.com/omniauth/omniauth/wiki/List-of-Strategies)
* Language: Ruby, jRuby and Rubinius

### Testing and Interactive debugging in the browser

![Testing and Debugging](https://user-images.githubusercontent.com/368013/28649530-e6ecf98c-72b8-11e7-86d8-1977aef69007.png)


## ACA Engine Next

Multi-process and make use of compiled code without compromising live updates.

* Language: Ruby and [Crystal Lang](https://crystal-lang.org/)
* Database: Possible migration to [Datanet](http://datanet.co/)
* Authentication: [*any](https://github.com/omniauth/omniauth/wiki/List-of-Strategies)
