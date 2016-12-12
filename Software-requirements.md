There are 3 primary components:

1. Engine Application ([Ruby based](https://www.ruby-lang.org/))
2. Database ([Couchbase](http://www.couchbase.com/))
3. Search Engine ([ElasticSearch](https://www.elastic.co/))


## Engine Requirements

1. [Ruby Installation](https://www.ruby-lang.org/en/documentation/installation/)
1. [Libuv](http://docs.libuv.org/en/v1.x/) installation requires [python 2.x](http://www.python.org/getit/) to be installed and available on the PATH
1. If the following commands succeed then the setup is complete
  1. `gem install bundler`
  1. `gem install rails`
  1. `gem install libuv`
  1. `gem install libcouchbase`

Windows users will additionally require:

- A copy of Visual Studio 2010 or later. [Visual Studio Express](http://www.microsoft.com/visualstudio/eng/products/visual-studio-express-products) works fine.
- A copy of [OpenSSL](http://slproweb.com/products/Win32OpenSSL.html) matching the installed ruby (x86 / x64)
- If using jRuby then [GCC](http://win-builds.org/stable/) is also required
  - Setup the paths as described on the gcc page
  - Add required environmental variable `set LIBRARY_PATH=X:\win-builds-64\lib;X:\win-builds-64\x86_64-w64-mingw32\lib`