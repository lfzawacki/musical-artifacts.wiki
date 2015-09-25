    TODO: lot's of content missing

## Setting up a development environment

This application is developed in Ubuntu, so these instructions apply to most Debian based distros. Feel free to edit it to add extra considerations for other environments.

### Dependencies

    rails4.2 ruby2.1.2 postrgresql >= 9.3 postrgresql-contrib >= 9.3

Install dependencies via `apt-get`:

    $ sudo apt-get install postgresql-server-dev-9.3 postgresql-contrib-9.3 \
      git-core zlib1g-dev build-essential libreadline-dev libssl-dev 

#### Install Ruby 2.1.2

I recommend installing [rbenv](https://github.com/sstephenson/rbenv#installation), with the optional step to install [ruby-build](https://github.com/sstephenson/ruby-build#readme). Then install ruby 2.1.2 like:

    $ rbenv install ruby 2.1.2

## Checkout the project's code and install gems

    $ git clone https://github.com/lfzawacki/musical-artifacts.git

Then go into the project directory and type:

    $ bundle install

### Create and seed the database

First copy the example settings file:

    cp config/settings.yml.example config/settings.yml

Make some modifications in the file before seeding the database if you want. Then run:

    bundle exec rake db:reset

### Run the server

    bundle exec rails s

## Tests

To run tests type:

    bundle exec rake

Before sending a patch or pull request remember to run the tests and add new ones.

Tests live inside the `tests/` directory and use the [minitest](http://blowmage.com/minitest-rails) and [capybara](http://blowmage.com/minitest-rails-capybara/) frameworks.
