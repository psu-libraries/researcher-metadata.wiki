RMD is a Ruby on Rails application, so the usual suspects here are:

* Ruby
* Gem (via Bundler)
* PostGRES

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

## Setup

### Configuration Files

Unless you're going to be testing the actual integration of each of these services, the contents of these files isn't important for getting our tests to pass:

    cp config/scholarsphere-client.yml.sample config/scholarsphere-client.yml
    cp config/activity_insight.yml.example config/activity_insight.yml
    cp config/azure_ad_oauth.yml.example config/azure_ad_oauth.yml
    cp config/orcid.yml.example config/orcid.yml
    cp config/pure.yml.example config/pure.yml

### Running Tests

Install phantomjs

    brew install phantomjs

Run the tests

    bundle install
    bundle exec rake db:create db:migrate
    bundle exec rspec

### Local Development

TBA: Need more info about OAuth configuration

