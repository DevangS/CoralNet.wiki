## Maintenance Notice

When a developer is updating the server code, manually changing something in the database, or simply restarting the server, it's highly recommended to put a notice on the site saying that the site is under maintenance.  That way, users get the message that they should pause their work (or continue at their own risk) until the site is no longer under maintenance.

To put up the maintenance notice:

1.  Locate templates/maintenance_notice.html on the server and open it with an editor.
2.  If you're not sure what to do, read the comments in maintenance_notice.html (they are instructions).
3.  Locate the line AFTER `{% endcomment %}` which reads something like `{# {% set_maintenance_time "10:30 PM" as maintenance_time %} #}`.  Uncomment this line (remove the `{#` and `#}`) and set the time according to the above instructions.  It's recommended to set the maintenance time at least several minutes later than the current time, to give users a bit of advance warning.
4.  Save your changes.

Then, once maintenance time has begun, start your maintenance work.

Once you've finished your maintenance work, take down the maintenance notice by commenting out the `set_maintenance_time` line.

## Unit Tests

### Test locations
All CoralNet unit tests are in tests.py files under each app, as of 2012 October 8.

### Requirements to run tests
* As noted on the [[Setup page|Setup]], "Python utilities and packages," you need to install PyYAML.  The [[fixtures|https://docs.djangoproject.com/en/dev/topics/testing/#fixture-loading]] we use in tests are written in YAML; compared to JSON or XML, YAML eases the process of writing fixtures by hand.  However, Python itself doesn't have a built-in YAML parser, so PyYAML is needed to be able to load these YAML fixtures.
* As noted on the [[Setup page|Setup]], "Final setup steps for Django," you may need to create the directories TEST_MEDIA_ROOT and TEST_PROCESSING_ROOT, as well as their sub-directories.
* Set the setting SOUTH_TESTS_MIGRATE to an appropriate value.  Typically, you'll want to set it to False to greatly speed up unit test running; but if you also want to test that the South migrations are correct, then set it to True.

### Running unit tests
* Django's _test_ management command, when run with no arguments, runs all unit tests from all installed apps, including third-party ones.  However, running third-party apps' tests is usually not necessary; it is mainly only done to confirm compatibility and correct installation of these apps.  Thus, CoralNet has a custom management command, _mytest_, which runs only CoralNet's tests, not third-party apps' tests.  Run this management command with `python manage.py mytest`.