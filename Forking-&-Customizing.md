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