## Dependencies

### Homebrew

You'll need this to install things like Redis, specialized executables, and development libraries for related gems need by the application, unless you're using docker for this (see below).

To install, go to: https://brew.sh/

### Ruby

Install the version specified in [.ruby-version](https://github.com/psu-libraries/psulib_blacklight/blob/main/.ruby-version)

There are a number of different version managers you can use:

* [rbenv](https://github.com/psu-libraries/psulib_blacklight/wiki/Upgrading-Ruby-Version-Using-rbenv)
* [asdf](https://asdf-vm.com/)
* [rvm](https://rvm.io/rvm/install)
* [chruby](https://github.com/postmodern/chruby)
* docker (see below)

### Docker

We use docker, by way of docker-compose, to manage dependencies such as Mariadb and Solr. You can even run the entire Rails app in its own container and eliminate the need for any local Ruby management and homebrew libraries; however, the performance it noticeably faster if you use your local machine for Ruby, Rails, and gems, while using docker for ancillary dependencies such as Solr and Redis.

Docker can be installed different ways. The easiest is probably to just use Docker Desktop.
See https://www.docker.com/products/docker-desktop

### Redis

Install via homebrew

    brew install redis                                                                                                                                        
    brew services start redis

Or, use the docker image (see below for specific instructions)


### Solr

While you can technically run this locally, it's much easier to just let docker deal with this (see below for specific instructions).

## Install the Application

### Clone the repo

    git clone git@github.com:psu-libraries/psulib_blacklight.git                                                                                              
    cd psulib_blacklight                                                                                                                                      
    bundle install
    bundle exec rake db:create db:migrate

If any gems fail to install, it's usually an indication that you need to install specific development libraries via homebrew. For example, the sqlite gem needs `brew install sqlite` to install properly.

The bundler gem is usually installed when you install Ruby, but a `gem install bundler` can fix that. Bundler may complain if the version of bundler you're running is different than the one listed in the Gemfile.lock. You can ignore it, or install the specific one with:

    gem install bundler -v [version listed in Gemfile.lock]

### Start Dependencies

If you want to use docker for Solr and Mariadb:

    docker-compose up --build solr db

If you've already built them, the omit the `--build` flag

To run everything (including the web container) in the background:

    docker-compose up -d

Changes in the ports or hosts of these services is specified in `settings.yml` or environment variables but all of them are set to their defaults in the docker-compose.yml and should not need changing.

## Setup and Testing                                                                                                                                                                                                                                                                                       
                                                                                                                                                              
Initialize the database and load the test data into Solr:
                                                                                                                                                                                                                                                                                         
    bundle exec rake db:create db:migrate
    bundle exec rake solr:create_collection
    bundle exec rake solr:update_config
    bundle exec rake solr:create_alias
    bundle exec rake solr:load_fixtures                                                                                                  

Run the test suite:

    bundle exec rspec

## Start the Application

    bundle exec rails s

And go to http://localhost:3000

Alternatively, you can use [puma-dev](https://github.com/puma/puma-dev)

## Indexing

Use [Traject](https://github.com/psu-libraries/psulib_traject#build-an-index)

To clean out data that is being preserved explicitly run:
    
    bundle exec rails solr:clean