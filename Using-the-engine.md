This document summarises how to administer the Udadisi engine.

## Starting up 

Once the engine application is launched navigate to your engine url (e.g. something like http://engine.udadisi.com/). 

You should see a welcome page and if all is well, a list of locations that have been set up on the engine. To manage these locations, and sources of data for them, see 'Managing Miners' below.

If you get the message, `Database: pq: database "udadisi" does not exist`, then you need to set-up the database tables required for the engine to store trends. To do this see 'First Time Setup / Database Reset'

## Managing Miners

Miners periodically extract key terms from a collection of data sources online. Over time the engine stores these terms and gives them a trending score based on various time intervals. 

You can set-up and manage data miners by clicking on 'Miners Admin' or navigating to `http://{your-engine-url-here}/admin/miners` and entering the password chosen when the engine was launched. At that address you should see a page with a list of miners and/or an option to 'Add Miner'. You should also see an option to 'Reset Miners' - this will remove all miners.

### Creating or Editing a miner

To set up a miner click 'Add miner'. To edit click 'Edit' on the row of the relevant miner to be updated. 

You will see a form with various fields. These should be: 

- Name - a name for the miner, this is just a description to help you distinguish it
- Source - the nature of the sources the miner will extract from (this is used to filter the results on the front-end interface)
- Location - the name of the city/location the mined data relates to. If it does not relate to any particular location, enter 'Unspecified', this is a special location name which will be displayed slightly differently on the front-end interface
- Latitude and Longitude - the coordinates of the city/location. This should be in a decimal format such as: `-12.231` or `54.245`. NB, these values will be ignored for the unspecified location. 
- Stop words - terms that you want ignored, this should be a list of words separated by a comma e.g. `test, http, really, global, time`
- URL - the address of the miner server, this will depend on the type of sources that are being mined. At present there are two servers setup. One for twitter, and another for RSS feeds from blogs, news sites, and for academic journal updates from Science Direct.  

Once you've saved this you should see the miner with the update details on the list of miners on the 'Miners Admin' page.

If you're setting up a miner for the first time, you'll need to configure its sources. You can do this via the 'Configure' link found in the list of miners on the 'Miners Admin' page. 

### Configuring Sources

When you click 'configure' you should see a page with a form. Depending on the type of miner you will be presented with various details to input. 

RSS configuration: 

- Name - any name you like, to distinguish the miner configuration
- Interval - the number of minutes before the miner should scan the sources for updates
- URLs - the urls of the RSS feeds to extract from, these should be separated by commas e.g. `http://www.scidev.net/south-asia/south-asia_rss.xml, http://wbws.worldbank.org/feeds/xml/bd_all.xml` etc
- Engine URL - this is the address of the engine e.g. `http://engine.udadisi.com`

Twitter configuration: 

- Name - any name you like, to distinguish the miner configuration
- Accounts to Mine - the names of the twitter accounts, without @ sign and separated by comma e.g. `practical_action, scidevnet` etc.
- Batch Size - ??? best left at 100
- Queue Time - ??? 60 best left at 60
- Engine URL - this is the address of the engine e.g. `http://engine.udadisi.com`
- Access Token, Access Secret, Consumer Secret, and Consumer Key - these are all Twitter API credentials, these can be found by logging into the twitter account you have associated with Udadisi and navigating to https://apps.twitter.com/ (NB you can re-use these credentials for all miner configurations)

## First Time Setup / Database Reset

You can set-up or reset the database by navigating to `http://{your-engine-url-here}/admin/`. 

Simply click `Build Database` to (re)create all the database tables needed to create miners and store trend data. Once you've done this, click `Create Indexes`. Adding indexes helps database performance. 

If you want to maintain existing miner setup but clear out trends data just hit `Clear Data`. 