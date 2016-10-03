
# Overview
Setting this project up can be fairly complicated because it heavily relies on its sister project aggresive-epsilon. In fact tests won't even pass unless you have this project already running.

## Step 1 - Downloading the project
* Download aggressive-epsilon to your documents folder:
`git clone https://github.com/umts/aggressive-epsilon.git`
* Download probable-engine (this project) as well:
`git clone https://github.com/umts/probable-engine.git`

## Step 2 - Databases
* Make the following databases.
   + `aggressive_epsilon_test` 
   + `aggressive_epsilon_development`
   + `probabledev`
   + `probabletest`
* cd into the aggresive-epsilon project folder.
* Run a quick `bundle exec rake db:seed` to set up the initial database for aggresive-epsilon.
   + Notice your local `api_key` will print out at the end, this is critical for making queries to the database. Copy it for later use.
* Back out into the folder above aggresive-epsilion and head into probable engine
* run a `bundle exec rake db:seed` here as well

## Step 3 - Configuring the api for probable-engine
* There are 3 notable files for this section:
   + `config/environments/development.rb` Where the api url for development environment lives.
   + `config/environments/test.rb` likewise but for the test environment.
   + `config/inventory_api_keys.skel.yml` the skeleton for the api keys.
* Rename `config/inventory_api_keys.skel.yml` to `config/inventory_api_keys.yml`
   + change the keys for `development` and `test` environments in `config/inventory_api_keys.yml` to the one that was generated during the seed.
* You may change the api url in the two environment config files, or you may leave it as its default, be sure to include `v1` at the end of the url

## Step 4 - Start aggresive-epsilon
* enter your aggressive-epsilon directory
* Force the port to be 4000 rather than the default 3000; `rails s --port 4000`



________________________________________________________________
# The lazy man's shortcut to setting up the api (which doesnt work atm)
Did that stuff above look to complicated? This will run the api on the staging server.
* rename `config/environments/test.travis.yml` to `config/environments/test.yml`
* rename `config/environments/development.travis.yml` to `config/environments/development.yml`
* reseed the database (it configures the remote one as well) `rake db:reset`


