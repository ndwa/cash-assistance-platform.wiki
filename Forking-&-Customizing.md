The best approach to customizing your deployment is to first Fork the code to your own repository.  

Once you fork the code, you can start customizing your application.  Here are preliminary guide to customizing the application:

## Fraud Checks

After applications are submitted, some automatic checks are run to test for duplicate apps. These are configured in fraud_checks.py. By default two fraud checks are included:

1. `AddressDedupCheck` - Flags applications with the same address as “Needs Review”.
2. `NamePhoneDedupCheck` - Flags more than one application with the same name/phone number combo as “Rejected”.

To add a new fraud check:
1. Subclass `BaseDedupCheck`
2. Call `apply_dedup_check` with your new class in `auto_update_application_statuses`

## Write your Own Form Question

Each form page consists of a [class-based view](https://docs.djangoproject.com/en/3.1/topics/class-based-views/) on `views.py`. To add a question to a page in the form:
1. Edit `models.py` to 1. include a new model field that will store the answer to your new question.
2. Identify the view in which the question should go on `views.py`.
3. Find the corresponding form_class in `forms.py`.
4. Create a new input field in the form (refer to the [django form docs](https://docs.djangoproject.com/en/3.1/ref/forms/)).
5. Find the corresponding template_name in `forms.py`.
6. Edit the template to include the new input field (refer to [django docs on templates](https://docs.djangoproject.com/en/3.1/topics/templates/)).

## Customizing form information

The settings file `config.py` contains several variables which customize several aspects of the form. The variables are:

* `usio_card_design_id_en`: The card design id for the [usio](https://usio.com/) payments (english).
* `usio_card_design_id_es`: The card design id for the [usio](https://usio.com/) payments (spanish).
* `customer_service_phone_number`: The payment amount made for an approved application, displayed in several places through the application text.
* `fund_name`: The name of the fund. This string can be internationalized with django’s [gettext function](https://docs.djangoproject.com/en/3.1/topics/i18n/translation/#standard-translation).

Before launching the application, make sure to set the application variables above according to your use case.

## Customizing form logo

The logo images are under the `static` folder in `app_ccf`. The `ndwa_es.png` and `ndwa_en.png` files control the logos shown in the top left corner of the application.

## Access Codes
Our default voucher code configuration supports 9-character codes consisting of lowercase alphabetic letters (excluding lowercase `'L'`, which can be mistaken for `'I'`). To configure the types of codes used, there are 3 places where code may need to be changed: 
1. **Code generation:** in `VoucherCodeGenerateView.form_valid()` of `staff/utils.py`, the parameters to generate_voucher_codes() control what kinds of codes are generated.
1. **Code format validation:** in the VoucherCode model itself in `app_ccf/models.py`, the validator controls what types of codes are valid.
1. **Form UI:** in `app_ccf/templates/vouchercode.html` and in class VoucherCodeForm of `app_ccf/forms.py`, the validation methods control what types of input are allowed on the application form page.

The dollar amount associated with an access code can also be configured. The default base payment amount for a batch of access codes (`VoucherCodeBatch.base_amount`) is pulled from the `'payment_amount'` field in `app_ccf/config.py`. Any additional amount adjustment for a specific access code (`VoucherCode.added_amount`) can be set in assign_voucher_code_amount(), which is called when an application is submitted with a particular code. For our use case, this method was used to add a fixed additional amount to applications with addresses in a specific metropolitan area.

### Text Messages
As described in the [Text Messaging component](https://github.com/ndwa/cash-assistance-platform/wiki/Text-Messaging) section, we already have set up the default text messages to be sent during specific stages (e.g., upon application submission). All message content is stored in Django message files (`app_ccf/locale/<language_code>/LC_MESSAGES/django.po`). This way of storing the message content can make the translation work easier. In the default setup, there are three messages and their msgids are the following:
* submission-text
* payment-confirmed-text
* rejection-text

To modify the message content, you simply need to edit the corresponding msgstr. You also need to run the following command for your update to take effect:
```
python manage.py compilemessages
```


