### Requirements:
* Access to Google Cloud Platform services (App Engine Flexible, Cloud SQL, and Google Cloud Storage)
* Domain Name (if you want a custom domain name) and certificate for HTTPS encryption

If this is your first time using GCP, please follow this [Django on appengine tutorial](https://cloud.google.com/python/django/flexible-environment) first to learn about the different components of this setup.  After doing so, you can follow the instructions for specific configuration instructions.

### Database Setup
1.  We’ll first setup our database using [Cloud SQL](https://cloud.google.com/sql).  Go to your [Cloud SQL console](https://console.cloud.google.com/sql/instances) (if you already have an account) and click on Create Instance.  
Choose PostgreSQL
2.  Follow the prompts and give it a name, password, choose a location and a database version, (we used PostgreSQL 12).  (Save the name/password for later)
3.  Once the database is created, copy the Connection Name.  It should look like this format <project-name:region-zone:dbname>.  You will also need this later.
4.  Create a new database in your postgreSQL instance. On the left hand side of the console, you should see a Databases icon.  Click on that and go to Create Database.  Name the database you want it to be, i.e. CAP.  

### Storage Setup
Create a google cloud storage bucket using the command line.  Hopefully you already have the [gcloud SDK](https://cloud.google.com/sdk/docs/install) installed by doing the tutorial. 

`gsutil mb gs://<your-gcs-bucket>`
`gsutil defacl set public-read gs://<your-gcs-bucket>`

where <your-gcs-bucket> is a name of the bucket you created.
### Compute Setup (App Engine)
1.  Follow the instructions on how to get set up on App Engine from the [tutorial](https://cloud.google.com/python/django/flexible-environment) earlier.
2.  Pull the latest code here with `git clone git@github.com:your_github_username/cash-assistance-platform.git`
You will need to make a couple edits to the following files:
Go into `app.yaml` and add the proper environment variables required to start Django.
Edit `ccf/settings_appengine.py`.  `STATIC_URL` and  `DATABASES['default']['HOST']` need to be changed.  You can copy `settings_appengine.py` into `settings.py`
3.  Edit `requirements.txt` file and add `gunicorn` into the requirements.txt
4.  We will now set up the remote database with `makemigrations` and `migrate` commands.  To do so, we will manually edit the settings_appengine.txt and change the default database credentials to the ones you created for PostgreSQL.  
```
DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.postgresql_psycopg2',
            'HOST': '/cloudsql/<your-cloudsql-connection-string>'
            'NAME': 'cap',
            'USER': '<database user>',
            'PASSWORD': '<password>',
            'PORT': '',
        },
    }
```

5.  Before running the migrations, Google requires you to run Cloud SQL Proxy on your local dev machine when configuring the remote database.  This ensures that communication between your local machine and the database is encrypted.  Please make sure to go back to the tutorial and setup cloud sql proxy.  
6.  After running cloud sql proxy, run `./manage.py makemigrations` and `./manage.py migrate` to our remote PostgreSQL database.
7.  Run `./manage.py collectstatic` to grab all static files into the static directory for upload
8.  Run `./manage.py compilemessages` to compile the text 
9.  If you would like to remove the database credentials from `settings.py` after the migration, you may do so now.  In the future, best practice would be to store them as environment variables to reduce risk of accidentally pushing the file to remote repository.  Go ahead and change back the credentials in `settings.py` 
9.  Sync the static files to your google cloud storage bucket `gsutil rsync -R static/ gs://<your-gcs-bucket>/static`
10. Run `gcloud app deploy`
