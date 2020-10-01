Some utility scripts are included for convenience. All utility script functions are also available in the staff portal interface.
* `generate_voucher_codes.py`
* `import_voucher_codes.py`
  * Together, generates a list of codes and imports them into the system
  * Example usage:
    * `./manage.py generate_voucher_codes codes.txt 10`
    * `./manage.py import_voucher_codes codes.txt`
* `invalidate_voucher_codes.py`
  * Invalidates a set of access (voucher) codes, either given through a list or by label association
* `update_app_statuses.py`
  * Updates the status of a set of applications, given through a list of application id
