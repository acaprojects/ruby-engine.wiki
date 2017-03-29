ACA Engine is a [Rails Engine](http://guides.rubyonrails.org/engines.html) meaning it is not standalone and requires a Rails application to run. This allows you the maximum flexibility to extend the functionality provided by Engine with your own APIs.


## Prepare your Rails Application

This is a basic guide to how to setup your Rails application.
You can either clone our existing Application Template or follow the guide below.

NOTE:: Rails 5 includes Spring, which is meant to improve load times however I find it loads old versions of code during development, leading to very weird bugs. I recommend disabling it: `export DISABLE_SPRING=1`


### Control Application Template

1. `git clone https://github.com/acaprojects/ruby-engine.git`
1. `git clone https://github.com/advancedcontrol/aca-device-modules.git`
1. `git clone https://github.com/acaprojects/ruby-engine-app.git`
1. `cd ruby-engine-app`
1. `bundle update` (to install dependencies)
1. `rails migrate:nodes` (ensures basic DB configuration is in place)
   * Edit `config/couchbase.yml` if you did not use the default bucket in couchbase
1. `bundle exec sg` (to run the application)

Once the the application is running, `ctrl-c` to quit, and you'll need to setup a domain

* See the [rake task definitions](https://github.com/QuayPay/coauth/blob/couchbase-orm/lib/tasks/add_domain.rake) (worth looking at this)
  1. Create and authority (this is the domain settings) `rake "domain:add_authority[Engine,http://localhost]"`
  1. Add a base app - backoffice uses this `rake "domain:add_app[Backoffice,http://localhost:3000]"`
     * NOTE:: if you should run this a few times with the different ports you might use.


### Setup and Control App from scratch

```bash
rails new ./ruby-engine --skip-spring --skip-active-record --skip-puma --skip-sprockets --skip-action-cable --skip-javascript --skip-turbolinks --api
```

This will build an cut down, API only, rails application called EngineApp (we primarily use Angular for user interfaces)

You’ll then need to add the following projects to the Gemfile:

```ruby
gem 'spider-gazelle', '~> 3.0'

# TODO:: we should package these up as GEMS? Probably only ruby-engine
gem 'orchestrator', path: '../ruby-engine'
gem 'aca-device-modules', path: '../aca-device-modules'

# Our Database Adapter
gem 'couchbase-orm'

# Authentication
gem 'doorkeeper-couchbase'
gem 'coauth', github: 'QuayPay/coauth', branch: 'couchbase-orm'
```

Then you’ll have to configure where you would like to mount orchestrator.
Edit: `./config/routes.rb`

```ruby
mount Orchestrator::Engine => "/control", as: "control"
```

You’ll need some couchbase configuration data too:

```bash
rails generate couchbase:config
```

Add STDOUT logging to the development environment: `./config/environments/development.rb`

```ruby
logger           = ActiveSupport::Logger.new(STDOUT)
logger.formatter = config.log_formatter
config.logger = ActiveSupport::TaggedLogging.new(logger)
```

Omniauth needs to be configured: `./config/initializers/omniauth.rb` (with a session store configured)

```ruby
Rails.application.config.session_store :cookie_store, key: '_engine_app_session'
Rails.application.config.middleware.use OmniAuth::Builder do
    provider :developer unless Rails.env.production?
end
```

You are now ready to perform steps 2 and 3 of the control template instructions