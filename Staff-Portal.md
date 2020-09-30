The Staff Portal is a secure site for fund administrators to view and edit
application data, generate access codes, and process payments. Two-factor
authentication is enforced to provide an additional level of security.

This page walks through the various actions an administrator can take, including:
1. [View & Edit Applications](#view--edit-applications)
2. [Run Fraud Checks & Process Payments](#run-fraud-checks--process-payments)
3. [Generate Access Codes](#generate-access-codes-voucher-codes)
4. [Add Users & Manage Permissions](#add-users--manage-permissions)

# View & Edit Applications

![image](https://user-images.githubusercontent.com/25941287/94732117-b1166500-031a-11eb-9c80-40fe39141060.png)

In the **"All Applications"** tab of the Staff Portal, users can view
applications, filter by various attributes, and click into individual
applications to view and edit details. A comprehensive history of user edits is
maintained and visible in the application details page.

# Run Fraud Checks & Process Payments

In the **"Payment Actions"** tab of the staff portal, users are directed through a 3-step process to complete
application approvals and process payments. For a flow chart illustrating how
application statuses advance during this process, see 
[Life of an Application](life-of-an-application).

**Step 0: Run Fraud Checks**

On the first screen, the payment administrator clicks a button to run
deduplication checks on all newly submitted applications (status = `submitted`).
These checks test for things like duplicate addresses, names, and phone numbers
(specific criteria is customizable - see [Forking & Customizing](forking-&-customizing)). 
In this step, all submitted applications have their status advanced to `approved`, 
`rejected` or `needs_review`.

**Step 1: Export Payments CSV**

After running the fraud checks, the wizard advances to a screen where the newly
approved applications are displayed and made available for export for payment.
Clicking “Download CSV” results in the download of a payments CSV that can be
uploaded to USIO, and advances application statuses to `sent_for_payment`.

Note: a history of all CSV downloads can be found in the “Payment History” tab.

**Step 2: Confirm Payments**

After confirming the payments with USIO, the final step of the payment process
is to click the “Mark as paid” button, which advances all of the application
statuses to `payment_confirmed`.

**Handling Flagged Applications** 

In Step 0, applications failing duplication checks
were flagged with the status `needs_review` or `rejected` and a descriptive
note. After filtering by status in the “All Applications” tab, an administrator
can click on individual applications and update their statuses to approved or
rejected after investigating the particular situation.

# Generate Access Codes (Voucher Codes)

![image](https://user-images.githubusercontent.com/25941287/94732915-ca6be100-031b-11eb-86b1-5010bd75a4b0.png)

Access code batches are generated and listed in the "Generate" and "Codes" tabs,
respectively. Note that “voucher code” appears in some places instead of 
“access code” – these are the same thing. “Voucher” was the term used earlier in 
the project and hasn’t been updated to “access” everywhere yet.

The following fields can be configured in the access code generation form: 
* **number of codes:** the number of codes to generate in this batch (set by default) 
* **alphabet:** the set of characters to generate each code from (set by default) 
* **code length:** the number of characters in each code 
* **affiliate / campaign / channel:** organizational labels for this batch of codes 
* **amount:** the by default, this is set to a default value for convenience and can be modified if needed 
* **expiration:** the date this batch of codes should expire

Generated code batches can be accessed in the History table through the CSV
column, which will download the list of codes in the batch in text format.

# Preapproved Addresses

Sometimes it is useful to automatically allow certain addresses (which would
otherwise be flagged by fraud checks), for example an organization center that
fills out many applications for its members. Addresses added to "Preapproved
Addresses" can be used to bypass address-related
[fraud checks](#run-fraud-checks--process-payments). An address can be
added to the list by inputting addr 1, city, state, and zip (addr 2 is not
included since it is variable and will not be standardized by USPS) along with a
note. Existing pre-approved addresses will be displayed below the form.

Preapproved addresses can also be imported in bulk through
`import_addresses.py` (see [utility script](utility-scripts) section).

# Add Users & Manage Permissions

In the **“Account”** tab of the staff portal, users can manage account details
and add users. Users created with “Super user” status will have more privileged
access than those with only “Staff”. Currently, super user status is required to
generate access codes and process payments. Different access levels for different
pages can be configured in `staff/views.py`.
