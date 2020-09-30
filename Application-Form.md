![CCF Application Form](https://user-images.githubusercontent.com/3700324/94735053-f9d01d00-031e-11eb-8957-717cde1ae084.gif)

Fund applicants begin their journey by receiving an access code code and proceeding to an online application. The experience is a mobile-friendly, multi-step form that presents eligibility criteria and collects applicant data, including contact and demographic information (for a comprehensive view of the data collected, see the section on the [`Application` schema](https://github.com/ndwa/cash-assistance-platform/wiki/schemas)).

Features of the application form include:
* **Localization** - The application is available in both English & Spanish.
* **USPS address verification** - Address issues such as missing apartments or unrecognizable addresses are detected and corrected on the front end, ensuring applicants’ funds make it to the right place.
* **Real-time access code verification** - A valid access code is required in order to submit the form; an access code can only be used once.
* **Pre-filled access codes** - Custom URLs can be used to prepopulate codes for the applicant, mitigating typo errors (e.g. ccf.myalia.org/abc-def-ghi will auto-populate the code `abc-def-ghi`).
* **Text message confirmation** - The applicant receives a text message upon successful form submission (see [Text Messaging](https://github.com/ndwa/cash-assistance-platform/wiki/Text-Messaging) section for details on SMS communication).

The form is styled using [Bootstrap](https://getbootstrap.com/docs/3.4/). In a commitment to supporting a mobile-friendly experience on low tech devices, little to no JavaScript is used, and the rendering is done server side leveraging Django templates.