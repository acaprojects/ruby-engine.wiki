There are 3 primary components:

1. Engine Application ([Ruby based](https://www.ruby-lang.org/))
2. Database ([Couchbase](http://www.couchbase.com/))
   * Versions 3.x and 4.x are supported
   * For OSX developers 3.x works on Sierra
3. Search Engine ([ElasticSearch](https://www.elastic.co/))


## Engine Requirements

1. [Ruby Installation](https://www.ruby-lang.org/en/documentation/installation/)
1. [Libuv](http://docs.libuv.org/en/v1.x/) installation requires [python 2.x](http://www.python.org/getit/) to be installed and available on the PATH
1. If the following commands succeed then the core ruby dependencies are installed
  1. `gem install bundler`
  1. `gem install rails`
  1. `gem install libuv`
     * This requires [python 2.x](http://www.python.org/getit/) for the build process
  1. `gem install libcouchbase`
     * This additionally requires [cmake](https://cmake.org/install/)

Windows users will additionally require:

- A copy of Visual Studio 2010 or later. [Visual Studio Express](http://www.microsoft.com/visualstudio/eng/products/visual-studio-express-products) works fine.
- A copy of [OpenSSL](http://slproweb.com/products/Win32OpenSSL.html) matching the installed ruby (x86 / x64)
- If using jRuby then [GCC](http://win-builds.org/stable/) is also required
  - Setup the paths as described on the gcc page
  - Add required environmental variable `set LIBRARY_PATH=X:\win-builds-64\lib;X:\win-builds-64\x86_64-w64-mingw32\lib`


## Couchbase and ElasticSearch

* Couchbase is the persistent source of truth in the system
* ElasticSearch is not a critical component and is only used for management
* ElasticSearch data is pulled directly from Couchbase - it is safe to delete ElasticSearch indexes
* Couchbase can be live updated with minimal disruption to a running system

### Basic Setup

1. Install Couchbase and create a new cluster
1. Download ElasticSearch and install the following plugins / helpers
  1. https://github.com/mobz/elasticsearch-head 
  1. https://github.com/couchbaselabs/elasticsearch-transport-couchbase
1. Configure ElasticSearch transport Couchbase
  * https://github.com/acaprojects/ruby-engine/blob/master/db/elasticsearch.yml
1. Configure ElasticSearch
  * Apply the template: https://github.com/acaprojects/ruby-engine/blob/master/db/es_template.json
  * Go here for a more [detailed guide](https://github.com/acaprojects/ruby-engine/tree/master/db) on performing these operations
1. XDCR (cross datacenter replicate) the data from Couchbase to ElasticSearch
  * http://developer.couchbase.com/documentation/server/4.5/xdcr/xdcr-create.html
  * See the ElasticSearch transport Couchbase git repo for more configuration details



