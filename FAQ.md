**What resources do I need to run a successful cash campaign using this platform?**

*   Engineer - Ideal requirements are knowledge with python, django and some
    cloud provider (AWS, GCP, Azure). Depending on experience, we estimate it
    will take 1-2 engineers, 2 weeks to customize and deploy this application.
    Familiarity with Django and AWS are a major plus, though we’ve done our best
    to document this in a way that assumes limited prior knowledge.
*   Operations - Managing the staff portal and the process of distributing out
    the codes. Processing payments and handling issues with 3rd party providers
    that are being used as part of the program (Twilio for text messaging,
    Avochato for sending out text messages, etc)
*   Customer Service - dealing with website issues, codes not working, not
    receiving cards

**What types of payments does the platform support?**

The platform is designed to work with [USIO](https://usio.com)’s Akimbo Now
Prepaid Incentive MasterCard Debit Cards. The current system will allow the user
to download a CSV file, which can be securely transferred to USIO in the
recognizable format for uploading to their card ordering system.

**I see a lot of references to “CCF” throughout the codebase. What is that?**

CCF refers to
[Coronavirus Care Fund](https://domesticworkers.org/coronavirus-care-fund), the
name of the NDWA fund the platform was initially built to support.

**Why use access codes?**

Access codes allow for a decentralized and scalable way of distributing money.
In our program, we work with hundreds of other organizations to help get money
to those in need and without knowing all the recipients beforehand, we rely and
trust on our partner organizations to give out the access codes properly. In
this scenario, we provide the codes to a trusted party, and these codes are then
distributed out. The codes must be handled with care and be treated as if they
are real money. While there are many benefits to using codes, the downside is
the extra care and attention of making sure codes do not get into the wrong
hands.
