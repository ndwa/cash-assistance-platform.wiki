![image](https://user-images.githubusercontent.com/8212590/94895285-1ff9d800-0459-11eb-96fb-5ba1fede8943.png)

CAP is a [Django](https://www.djangoproject.com/) web application, consisting of 2 modules:
* Application Form (`app_ccf`)
* Staff Portal (`staff`)

URLs are dispatched to the appropriate views based on a URL configuration defined in `ccf/urls.py`.

A PostgreSQL database is used for data storage (see Schema details in the following section).

The form is styled using [Bootstrap](https://getbootstrap.com/docs/3.4/). In a commitment to supporting a mobile-friendly experience on low tech devices, little to no JavaScript is used, and the rendering is done server side leveraging Django templates.