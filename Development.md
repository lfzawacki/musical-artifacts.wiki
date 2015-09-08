    TODO: lot's of content missing

## Setting up a development environment

### Dependencies

    rails4.2 ruby2.1.2 postrgresql >= 9.3 postrgresql-contrib >= 9.3

### Install gems

    bundle install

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
