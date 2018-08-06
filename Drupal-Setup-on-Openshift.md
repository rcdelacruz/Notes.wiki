```
$ oc new-project drupal
$ oc new-app postgresql-persistent --name database --param DATABASE_SERVICE-NAME=database --param POSTGRESQL_DATABASE=<database_name> --param POSTGRESQL_USER=<username> --param POSTGRESQL_PASSWORD=<password>
$ oc new-app php~https://github.com/rcdelacruz/drupal-openshift.git
```
Follow the Drupal setup wizard.

Then use `oc rsync` after if there are changes, e.g. `settings.php`, `services.php`