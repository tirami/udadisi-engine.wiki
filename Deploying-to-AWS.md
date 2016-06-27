Go to the EB dashboard and hit 'Create new application' and then 'Create web server'. Follow the steps about naming the environment.

Under 'Environment Type' choose 'Preconfigured - Docker > Go' as the 'Predefined configuration' and 'Single instance' in the 'Environment type' drop down. 

Under application version you will need to upload the source files as a zip.

Create a zip file of the project source files:

    zip -r app.zip *

From the AWS Elastic Beanstalk console select the app and then select the upload & deploy button.

Select the app.zip file and hit 'next'.

Next you can skip adding additional resources, and you can use the defaults for 'Configuration Details', unless you'd like to enable remote log into the server. 

Under 'Environment tags' you should fill in the environment variables outlined on the readme. The next section will be the Environment Tags. The variables you'll need to set are ADMIN_USERNAME, ADMIN_PASSWORD, DB_PASSWORD, and POSTGRES_DB. 

The ADMIN variables are just the credentials the admin uses when they login into the web interface. These can be changed to whatever you like. POSTGRES_DB is the endpoint location of the RDS instance (e.g. udadisidb.xxxxxyz.eu-west-1.rds.amazonaws.com).

After the enviromnent vars are set you can use the default options in the Permissions section. 
