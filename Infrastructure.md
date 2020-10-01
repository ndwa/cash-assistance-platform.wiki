The infrastructure required for CAP was intentionally created to be as simple as possible.  The infrastructure involved can be any compute server and postgres database.  The existing deployment currently uses AWS but has been successfully deployed on Google Cloud as well.  We will describe the infrastructure components that were used as part of this program.  

* Compute
  * [Elastic Beanstalk](https://aws.amazon.com/elasticbeanstalk/)
    * Since there were no specific compute requirements that needed customization at the host level, elastic beanstalk provided the easiest and simplest solution for auto-scaling and integration with other AWS services.  
* Database / Storage
  * [RDS - Postgresql](https://aws.amazon.com/rds/postgresql/)
    * CAP relies on Postgresql for storage of all platform data.  Make sure to turn on encryption and backups when using. [High availability](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html) is definitely a plus if uptime and availability is critical for your platform.  
* Reporting and Dashboards
  * Google [Datastudio](https://datastudio.google.com/overview) - Datastudio provided easy access to graphs and charts for program visibility to all stakeholders in our programs. 
* Supporting Platforms
  * [USPS](https://www.usps.com/business/web-tools-apis/) (Required, Free) - USPS provides a free API used in the application for address verification and address update suggestions. [Free USPS Registration URL](https://registration.shippingapis.com/). After registration a USPS User ID will be emailed to you. That should be entered in the USPS_USER_ID environment variable
  * Twilio - Twilio is optional but is the basis for how we communicate the status of applications with applicants via text messaging
  * Avochato
  * Intercom
  * Usio
