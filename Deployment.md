In this section, we will walk through deploying on Amazon Web Services and Google Cloud Platform.  These are not full production guides but pointers on how you would get this deployed in each of these environments.  Parts that we do *NOT* cover in depth are
* Logging
* Security (although most best practice settings are default to stronger security including multi-factor auth and https
* High Availability (database backups, read-replicas, failover)
* Sizing of instances and databases
* Performance (using elastic beanstalk and app engine should automatically deal with high scaling needs)