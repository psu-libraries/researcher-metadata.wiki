RMD is a Ruby on Rails application, so the usual suspects here are:

* Ruby
* Gem (via Bundler)
* PostGRES
* NodeJS

## Dependencies

### Homebrew

You will need this to install things like PostGRES, phantomjs, and any other specialized executables, and development libraries for related gems need by the application.

To install, go to: https://brew.sh/

### Ruby

Install the version specified in [.ruby-version](https://github.com/researcher-metadata/blob/main/.ruby-version)

There are a number of different version managers you can use:

* [rbenv](https://github.com/psu-libraries/psulib_blacklight/wiki/Upgrading-Ruby-Version-Using-rbenv)
* [asdf](https://asdf-vm.com/)
* [rvm](https://rvm.io/rvm/install)
* [chruby](https://github.com/postmodern/chruby)

### NodeJS

Install the version specified in [.node-version](https://github.com/researcher-metadata/blob/main/.node-version)

Options include:

* [asdf](https://asdf-vm.com/)
* brew

## Setup

### Configuration Files

Unless you're going to be testing the actual integration of each of these services, the contents of these files isn't important for getting our tests to pass:

    cp config/scholarsphere-client.yml.sample config/scholarsphere-client.yml
    cp config/activity_insight.yml.example config/activity_insight.yml
    cp config/azure_ad_oauth.yml.example config/azure_ad_oauth.yml
    cp config/orcid.yml.example config/orcid.yml
    cp config/pure.yml.example config/pure.yml

### Running Tests

Run the tests

    bundle install
    bundle exec rake db:create db:migrate
    bundle exec rspec

### Local Development

Using vault, obtain the current client id and secret keys. If you have vault configured via command line, you can do this with

    vault kv get secret/app/rmd/local

You can also visit https://vault.dsrd.libraries.psu.edu

Note the values for `client_id` and `client_secret` and update your `azure_ad_oauth.yml` file

    development:                                                                                                               
      client_secret: [client_secret]                                                                    
      client_id: [client_id]                                                                       
      oauth_app_url: https://login.microsoftonline.com/                                                                     
      oauth_token_url: /7cf48d45-3ddb-4389-a9c1-c115526eb52e/oauth2/v2.0/token                                              
      oauth_authorize_url: /7cf48d45-3ddb-4389-a9c1-c115526eb52e/oauth2/v2.0/authorize 

Your local application should now be configured to authenticate with OAuth, but you will need to create an account for yourself within RMD.

    User.create(first_name: [First], last_name: [Last], is_admin: true, penn_state_identifier: [Access ID], webaccess_id: '[Access ID])

Start up the application

    yarn install
    bundle exec rails s
    

