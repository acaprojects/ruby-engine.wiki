Just in case you ever need a bug solved before it makes it into a release.

1. Install [Maven](https://maven.apache.org/download.cgi)
1. `git clone https://github.com/couchbaselabs/couchbase-capi-server.git`
   1. `cd couchbase-capi-server`
   1. `mvn install`
   1. Make note of the version number of couchbase-capi-server
1. `git clone https://github.com/couchbaselabs/elasticsearch-transport-couchbase.git`
   1. `cd elasticsearch-transport-couchbase`
   1. `git checkout 2.es.ver`
   1. `vim pom.xml` and make sure the version of couchbase-capi-server matches the one installed
   1. `mvn package`

We did this to solve this issue we were having
https://github.com/couchbaselabs/elasticsearch-transport-couchbase/issues/153