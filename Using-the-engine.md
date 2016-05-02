This document summarises how to administer the Udadisi engine.

## Starting up 

Once the engine application is launched navigate to your engine url (e.g. something like http://engine.udadisi.com/). 

You should see a welcome page and if all is well, a list of locations that have been set up on the engine. To manage these locations, and sources of data for them, see 'Managing Miners' below.

If you get the message, `Database: pq: database "udadisi" does not exist`, then you need to set-up the database tables required for the engine to store trends. To do this see 'First Time Setup / Database Reset'

## Managing Miners

Miners periodically extract key terms from a collection of data sources online. Over time the engine stores these terms and gives them a trending score based on various time intervals. 

You can set-up and manage data miners by navigating to `http://{your-engine-url-here}/admin/miners` and entering the password chosen when the engine was launched. 

## First Time Setup / Database Reset

You can set-up or reset the database by navigating to `http://{your-engine-url-here}/admin/`. 

Simply click `Build Database` to (re)create all the database tables needed to create miners and store trend data. Once you've done this, click `Create Indexes`. Adding indexes helps database performance. 

If you want to maintain existing miner setup but clear out trends data just hit `Clear Data`. 