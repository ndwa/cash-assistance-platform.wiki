This section summarizes the usage of each schema and the fields they contain.

The following example shows the relationship between several schemas:

![image](https://user-images.githubusercontent.com/8212590/94895204-f345c080-0458-11eb-83f3-9146526a23c9.png)

## Application
The Application model is used to store the state of the application while form is being filled out as well as after it is submitted. Most of the fields directly capture inputs from the form (e.g. `first_name`, `household_size`, `vouchercode_str`) while several fields are automatically set or only used internally (e.g. `usps_verified`, `status`, `vouchercode`).

An Application's status update history is stored through its association to zero or more StatusUpdate objects (see methods below for usage).

An Application is also (once submitted) associated with a VoucherCode. See the VoucherCode section for more details.

Application also contains several instance and class methods:
* `save()` overrides the default save method and updates `submitted_date` and `status_last_modified` (as well as creating a StatusUpdate) if appropriate. It also calls `full_clean()` to ensure all form fields are valid and required fields are filled in.
* `bulk_update_status()` is a class method that updates the status for a group of applications together. It combines the speed of the normal bulk query `update()` method with the special functionality of our custom `save()` method.
* `get_full_address()` returns the Application's full address in a standard format friendly for text messaging.


| Field Name                      | Description                                                                                                                                                                                                                                                                                                       |
|---------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| first_name                      | A string storing the code itself.                                                                                                                                                                                                                                                                                 |
| last_name                       | The VoucherCodeBatch the code belongs to. Stores other fields common to all codes in the batch.                                                                                                                                                                                                                   |
| type_of_work                    | The type of work the applicant does. Multiple choice.                                                                                                                                                                                                                                                             |
| age_range                       | The age range of the applicant. Multiple choice.                                                                                                                                                                                                                                                                  |
| household_size                  | The household size of the applicant. Integer.                                                                                                                                                                                                                                                                     |
| household_income                | The household income range of the applicant. Multiple choice.                                                                                                                                                                                                                                                     |
| ethnicity                       | The ethnicity of the applicant. Optional, can select any number of choices.                                                                                                                                                                                                                                       |
| gender                          | The gender of the applicant. Optional, can select any number of choices.                                                                                                                                                                                                                                          |
| language                        | The language in which the applicant chooses to fill out the application. Multiple choice (currently English and Spanish).                                                                                                                                                                                         |
| phone_number                    | The phone number of the applicant.                                                                                                                                                                                                                                                                                |
| email                           | The email address of the applicant. Optional.                                                                                                                                                                                                                                                                     |
| addr1                           | Line 1 of the applicant's address.                                                                                                                                                                                                                                                                                |
| addr2                           | Line 2 of the applicant's address.                                                                                                                                                                                                                                                                                |
| city                            | City of the applicant's address.                                                                                                                                                                                                                                                                                  |
| state                           | State of the applicant's address.                                                                                                                                                                                                                                                                                  |
| zip_code                        | Zip code of the applicant's address.                                                                                                                                                                                                                                                                               |
| usps_verified                   | True if the user provided a verified USPS address.                                                                                                                                                                                                                                                                |
| usps_standardized               | True if the user selected a standardized version of the address.                                                                                                                                                                                                                                                  |
| signature                       | The text the applicant types in as their signature.                                                                                                                                                                                                                                                               |
| application_id                  | The UUID primary key of the application objects, generated automatically.                                                                                                                                                                                                                                         |
| vouchercode                     | The VoucherCode associated with this application, attached upon submission. This field does not explicitly exist but is generated through the <application> ForeignKey on VoucherCode itself.                                                                                                                     |
| vouchercode_str                 | The actual code string for the associated VoucherCode. Used to store the access (voucher) code input while the form is being filled out.                                                                                                                                                                          |
| submitted_date                  | The submission timestamp for the application.                                                                                                                                                                                                                                                                     |
| status                          | The current status of the application, updated whenever it reaches a new stage of processing. Changing the status will update status_last_modified and create a StatusUpdate object storing a record of the status change. Multiple choice. Examples include SUBMITTED, APPROVED, SENT_FOR_PAYMENT, and REJECTED. |
| status_last_modified            | The last time the status was modified, set automatically in save().                                                                                                                                                                                                                                               |
| note                            | An optional field for use in the staff portal to record notes about the application.                                                                                                                                                                                                                              |
| payment_confirmed_reminder_sent | Boolean used to keep track of whether a PAYMENT_CONFIRMED reminder text message has already been sent to the applicant.                                                                                                                                                                                           |

## VoucherCodeBatch
A VoucherCodeBatch stores a set of VoucherCodes created at the same time with the same properties.


| Field Name      | Description                                                         |
|-----------------|---------------------------------------------------------------------|
| created         | The date(time) the batch was created                                |
| user            | The username of the staff portal user who created the batch.        |
| num_codes       | The number of codes in the batch.                                   |
| code_length     | The length of each code in the batch.                               |
| alphabet        | The set of characters the codes are created from.                   |
| base_amount     | The base dollar amount set for the batch.                           |
| expiration_date | The date the codes are set to expire.                               |
| affiliate       | A text label indicating the affiliate the batch is associated with. |
| campaign        | A text label indicating the campaign the batch is associated with.  |
| channel         | A text label indicating the channel the batch is associated with.   |

## VoucherCode
A VoucherCode stores a single access code to be redeemed by at most one Application. VoucherCode contains the fields specific to a single code, although it contains several `@property` getters that allow VoucherCodeBatch fields to be directly accessed. VoucherCode also stores the final dollar amount value for the code, which is the sum of the base_amount from the VoucherCodeBatch and any additional added_amount from the VoucherCode itself. For more information on configuring the amount-related fields, see the Access Codes section under Forking & Customizing CAP.

| Field Name   | Description                                                                                                                   |
|--------------|-------------------------------------------------------------------------------------------------------------------------------|
| code         | A string storing the code itself.                                                                                             |
| batch        | The VoucherCodeBatch the code belongs to. Stores other fields common to all codes in the batch.                               |
| added_amount | The dollar amount adjustment for this specific code. Total amount for this code = code.batch.base_amount + code.added_amount. |
| is_active    | True iff the code has not been manually invalidated.                                                                          |
| application  | The Application that redeemed this code, if it exists.                                                                        |
| worker       | The Worker associated with this code, if one exists.                                                                          |

## VoucherCodeAttempt
The VoucherCodeAttempt table stores a log of attempts to redeem a VoucherCode, either on the initial access code input screen or on final submission of the application.

| Field Name | Description                                                                                                                                                                           |
|------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ip_address | The IP address from which the attempt occurred.                                                                                                                                       |
| action     | An code representing which action triggered an access (voucher) code check (VOUCHER_CODE_CHECK for the initial access code check, APPLICATION_REVIEW for the final submission check). |
| time       | The timestamp of the attempt.                                                                                                                                                         |
| code       | The access (voucher) code string that was attempted.                                                                                                                                  |
| status     | A status code representing either a success or the reason for failure.                                                                                                                |