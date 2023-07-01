# Welcome to the home-photo-bank wiki!

## Trouble shooting

Occasionally (once a year or two) the service won't restart. Try...

Kill the server process, then: 

`lein clean`

`cd ~/.m2` `rm -r repository/`

Then `cd` into the project directory and:

`lein deps`

Finally, restart the server process: 

`~/bin/run_photo_bank` 