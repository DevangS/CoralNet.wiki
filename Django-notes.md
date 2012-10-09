This page is for notes about Django that are relevant to CoralNet development.  This page isn't meant to be a re-wording of the entire [[Django documentation|https://docs.djangoproject.com/en/1.4/]]; its main purpose is to emphasize certain CoralNet-relevant points while offering some additional tips and links.  However, in theory, a Django expert could skip this page entirely and just read the [[CoralNet documentation|CoralNet documentation]].

## Unit Tests

See "Unit tests" in the [[CoralNet documentation]] for additional CoralNet-specific info.

### Basic resources

* [[Django docs|https://docs.djangoproject.com/en/1.4/topics/testing/]] - General info, how to write tests, how to run tests, Django-specific tools, Django-specific assert statements
* [[Python's unittest docs|http://docs.python.org/library/unittest.html]] - info about Python unit tests (not specific to Django or web frameworks), general unit test assert statements
* Sample advice on what kind of functionality should be tested: [[1|http://stackoverflow.com/questions/465065/writing-unit-tests-in-django-python]] [[2|http://stackoverflow.com/questions/2188551/writing-good-tests-for-django-applications]]

### Requirements

* Ensure that the Django MySQL user has all privileges on the test database.  For more info, see the [[Setup page|Setup]], under "Create a database and a user".
* By default, [[settings.DEBUG is set to False for unit tests|https://docs.djangoproject.com/en/1.4/topics/testing/#other-test-conditions]], even if our settings file specifies it as True.  Thus, if you haven't already done so, you should make sure your development copy can run the server with settings.DEBUG == False.  This includes making sure static files are collected at settings.STATIC_ROOT; if this is not done, then running any test that uses the [[Test Client|https://docs.djangoproject.com/en/dev/topics/testing/#module-django.test.client]] may result in static-file-related errors (such as `The system cannot find the path specified: u'css/master.css'`).

### Running unit tests

* `manage.py test` - Runs all tests of all apps in settings.INSTALLED_APPS, including third-party apps.  Note that running third-party apps' tests is mainly only done to confirm compatibility and correct installation of these apps.  In the normal workflow, it is typically only necessary to run tests for the apps we wrote.
    * Note: As of 2012 May 14, certain userena tests fail.  This appears to be a [[problem in userena's test code|https://github.com/bread-and-pepper/django-userena/issues/75]] instead of a problem related to CoralNet.
* `manage.py test [appname[.classname[.methodname]]]` - Runs only tests of a specific app, or a specific test class, or a specific test method.  Examples: `manage.py test images`, `manage.py test images.ImageUploadTest`, `manage.py test images.ImageUploadTest.test_image_upload_success`
* If you use [[PyCharm|http://www.jetbrains.com/pycharm/]], you can do the equivalent of `manage.py test [appname[.classname[.methodname]]]` by right-clicking a test module, class, or method, and then selecting _Run 'Test: ...'_ in the context menu.

Tip: If you're changing the project code, and you find that a test is failing when it didn't before, it can indicate either of two things: (1) You broke some functionality. (2) The functionality has changed and the test needs to be changed to reflect that.

### Writing unit tests

A test class inherits from [[unittest.TestCase|https://docs.djangoproject.com/en/dev/topics/testing/#testcase]] (or a subclass of it, like [[django.test.TestCase|https://docs.djangoproject.com/en/dev/topics/testing/#django.test.TestCase]], or BaseTest and ClientTest in lib/test_utils.py).

A single test is a test method within a test class.  To specify a test class's test methods, either define a test suite for the class, or don't define a suite and simply prefix each test method's name with _test_.  [[Read here for more info|http://docs.python.org/library/unittest.html#organizing-test-code]].

You can specify initial database data for tests by providing [[fixtures|https://docs.djangoproject.com/en/dev/topics/testing/#fixture-loading]].

* When writing fixtures, try to avoid hard-coding object IDs: [[specify the pk field as null|http://stackoverflow.com/questions/1499898/django-create-fixtures-without-specifying-a-primary-key]] and use [[natural keys|https://docs.djangoproject.com/en/dev/topics/serialization/#natural-keys]].  This can't always be done, however; for example, IDs will need to be hard-coded for Users and Groups until [[this Django ticket|https://code.djangoproject.com/ticket/13914]] is accepted and incorporated into a Django release.
* Watch out for [[circular foreign key references in MySQL's InnoDB|http://www.mail-archive.com/django-users@googlegroups.com/msg66968.html]], which is the database engine we use.
* Fixtures can only specify initial database data, not initial files in the filesystem (like initial media, image processing files, etc.).  There is no scheme for specifying initial files yet.  However, we do have a directory for sample files that may be uploaded during tests: see settings.SAMPLE_UPLOADABLES_ROOT.

When writing a new test class:

* Inherit from lib.test_utils.ClientTest if the test will be using the [[test client|https://docs.djangoproject.com/en/dev/topics/testing/#module-django.test.client]].  This allows testing somewhat high-level web browser operations like requesting URLs and submitting forms.
* Inherit from lib.test_utils.BaseTest if the test won't be using the test client.
* If other functionality is needed:
    * Write your own subclass of BaseTest or ClientTest. If you write your own setUp() or tearDown() methods, don't forget to call the parent class's setUp() or tearDown() as well.
    * If you want to write pieces of functionality that can be combined into an arbitrary set of components, write test component classes.  These test components can be included in any test class by overriding the BaseTest class variable _extra_components_.  For an example of a test component class, see lib.test_utils.MediaTestComponent; for an example of a test class that uses test components, see images.tests.ImageProcessingTaskTest.

Tip: Maintain meaningful names for test classes and methods, and whenever possible, maintain large numbers of small test methods instead of small numbers of large test methods.  That way, if a test fails, it's easier to tell what kind of test failed.