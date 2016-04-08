##ERMrest.js
ERMrest.js is a JS library for REMrest services. It uses container-like objects (Schema, Table, Column...) and puts management methods on them. For example, `Schema.delete()` is used to delete this schema. The API sketch can be viewed here: https://github.com/informatics-isi-edu/ermrestjs/wiki/ERMrest-Programmatic-API-Sketch

##What to test
For now, only unit test is used in ermrest.js. Some examples of what might be tested:

1. Objects shall be created correctly. 

  - According to API, `delete()` method is expected to be defined on `Schema` object.

2. Methods shall generate correct URI path.
  - There is a `Schema` object with URI `https://dev.isrd.isi.edu/ermrest/catalog/1/schema/legacy`. When it is used to retrieve a `Table` object (using `Schema.getTable(‘dataset’)`), the `Table` object should initialize its URI to be `https://dev.isrd.isi.edu/ermrest/catalog/1/schema/legacy/table/dataset`.

##Fake Backend
Since we only want to unit test the front end, a fake backend is recommended (by AngularJS testing team). That means data returned from the server has to be manually defined in test files (.json).

Pros: 
-  A fake backend is faster than requesting to the server
-  It avoids testing things twice (assuming ERMrest backend service has been well tested)

Cons:
-  It's time-consuming to configure every scenario

##Tools used
- **Makefile**: to invoke NPM, Bower to install packages necessary for running tests and invoke Karma (which will run the tests).
- **NPM**: to install NodeJS package, such as Karma and Bower.
- **Bower**: to install JS libraries, such as Angular and jQuery.
- **Karma**: Karma is a JavaScript command line tool that can be used to spawn a web server which loads your application's source code and executes your tests. You can configure Karma to run against a number of browsers, which is useful for being confident that your application works on all browsers you need to support. Karma is executed on the command line and will display the results of your tests on the command line once they have run in the browser.
- **Jasmine**: Jasmine provides functions to help with structuring your tests and also making assertions.

More about Karma and Jasmine: https://docs.angularjs.org/guide/unit-testing



