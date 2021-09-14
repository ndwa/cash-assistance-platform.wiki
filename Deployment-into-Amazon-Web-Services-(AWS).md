### **Requirements:**

*   Access to Elastic Beanstalk and Amazon RDS PostgreSQL
*   Domain Name (if you want a custom domain name) and certificate for HTTPS
    encryption

If this is your first time using AWS and elastic beanstalk, please follow this
[tutorial](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create-deploy-python-django.html#python-django-setup-venv)
to get some background on running a simple django environment in elastic
beanstalk. Once you have forked the code, you can follow these instructions on
deploying to AWS. This tutorial uses a local database and is not suitable for
production. We will be creating a new database and deploying the code to elastic
beanstalk.

### Database Setup

For this setup, we will be using
[Amazon RDS for PostgreSQL](https://aws.amazon.com/rds/postgresql/)

1.  Go to Amazon RDS and click Create database
2.  Choose Easy Create and choose PostgreSQL (the one with the elephant)
3.  Select DB instance identifier, username and password
4.  If you would like to dig into the details, please review the Easy Create
    settings.
5.  After the database is created, you can view the database and find the
    endpoint. It should look something like this:
    example.us-east-2.rds.amazonaws.com. You will have to connect to the
    endpoint in order to create a DB inside of PostgresQL for Django.
6.  Connect to your database using your endpoint, username and password using a
    client of your choice. Either download a psql client or use [pgadmin](https://www.pgadmin.org/). (Make
    sure the database is accessible by configuring your security groups to allow
    for remote access)
7.  Create a database and remember the name of the database that you created.
    For example, once you are connected from within the client, to create a database name called CAP, you can enter the psql command `CREATE
    DATABASE CAP`

At this point, you should have the following accessible for the next step:   
**Database Endpoint:** example.us-east-2.rds.amazonaws.com      
**Database Name:** cap   
**Username:** username  
**Password:** password 

### Compute Setup - Elastic Beanstalk

The easiest way to initially set up elastic beanstalk is to download the elastic
beanstalk CLI and do it through the command line. 

1.  Configure the EB CLI using this tutorial. The quick version of this is to run
`eb init -p python-3.7 cap-server` which will create an application in elastic
beanstalk for you. 
2. Create the environment in which this application will run.
Each application can host multiple environments. `eb create cap-env` will
create an environment called cap-env, which is the actually compute server that
will run the application. Make sure to choose Python 3.7 on Amazon Linux 2 for
compatibility. 
3.  Before actually deploying, you will need to set several variables
in your environment. 

```
DJANGO_SECRET_KEY = See Local Dev Setup Section on generating a key 
DJANGO_SETTINGS_MODULE = shows where settings file is located (ccf.settings) 
RDS_DB_NAME = name of the database that was created earlier, i.e. cap RDS_HOSTNAME = hostname or endpoint of how to reach the database
RDS_USERNAME = username 
RDS_PASSWORD = password 
USPS_USER_ID = UspsUserId
<OPTIONAL> TWILIO_ACCOUNT_SID 
<OPTIONAL> TWILIO_AUTH_TOKEN 
<OPTIONAL> TWILIO_SMS_SENDER
<OPTIONAL> TWILIO_SERVICE_SID
``` 

To set environment variables in the command line, you can use
<eb setenv> to set the variables.

Example: `eb setenv RDS_DB_NAME=cap RDS_USERNAME=user RDS_PASSWORD=password` etc etc

Type `eb status` to confirm that you are deploying to the right
application/environment.   
4.  Pull the latest code here with git clone
git@github.com:your_github_username/cash-assistance-platform.git  
5. Run make migrations and migrate to your production database as you created above. (See
local dev documentation) Run compilemessages and collectstatic    
6. Once the code is cloned into your directory, you can deploy it into your application with
`eb deploy` will deploy it to the settings that you configured when setting up the environment. `eb open` will open the app.  
7.  <TODO> insert instructions on how to setup custom domain and certificates
