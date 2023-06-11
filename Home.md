# What is this program ?
This is a project idea I had a while ago, I wanted a way to collect player statistics (aka "scrobbling") from cmus.  
I first looked at existing projects that connect to the lastfm/librefm API but I didn't use them because I wanted an easier and more flexible way to collect and query the data. So I had this idea of a scrobbler that saves all of its data locally. The reason why I chose Ruby is because I started learning it when I had this idea and was looking for things to do in that language.

# Project structure
Quick explanation of what each file does.

* `main.rb`: contains the main loop of the program, it will get and parse the cmus status every 10 seconds then send it to other scripts.
* `scrobble_json.rb`: reads the `scrobble_data.json` file and puts its data in the DB
* `config.rb`: read the config file and sets the config's global values
* `scrobble_stats.rb`: generates stats from the JSON files and dumps them in the `stats.json` file
* `database.rb`: contains all the queries to the database
* `db_init_script.sql`: SQL script to execute on the database to initialize its schema
