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

##Tools and libraries used
- **Makefile**: to invoke NPM, Bower to install packages necessary for running tests and invoke Karma (which will run the tests).
- **NPM**: to install necessary NodeJS package, such as Karma and Bower.
- **Bower**: to install necessary JS libraries, such as Angular and jQuery.
- **Karma**: Karma is a JavaScript command line tool that can be used to spawn a web server which loads your application's source code and executes your tests. You can configure Karma to run against a number of browsers, which is useful for being confident that your application works on all browsers you need to support. Karma is executed on the command line and will display the results of your tests on the command line once they have run in the browser.
- **Jasmine**: Jasmine provides functions to help with structuring your tests and also making assertions.

More about Karma and Jasmine: https://docs.angularjs.org/guide/unit-testing

- **Angular**: AngularJS framework, installed by Bower
- **Angular-mocks**: provides `ngMock` module in AngularJS, used to inject and mock Angular services within unit tests, installed by Bower
- **jQuery**: to enable easier server returned data configuration
- **Travis CI**: to automatically run tests on Travis servers every time a commit is pushed

##File structure
Most of the test-related code have been written in `/test`. `/test/*.spec.js` are the test files, `test/karma.conf.js` is the conf file of Karma, `/test/mock_data/*.json` are fake backend data to be returned.

```sh
/ermrestjs
    /node_modules
    ...
    /test
        01.client.spec.js
        02.schema.spec.js
        karma.conf.js
        /mock_data
            catalog.1.schema.data.json
```
##Karma configuration
The tests will be run using (which is specified by Makefile and wrapped in `npm test`)
```sh
node_modules/.bin/karma start test/karma.conf.js
```
`karma.conf.js` specifies what browsers (Chrome, Firefox...) to be used to test, what files (libraries and test files) to be loaded in the browser and testing framework (Jasmine) to be employed, etc.

##How to write tests
####Including AngularJS module
####Injecting AngularJS services
####$httpBackend and JSONFixtures
flush
####Potential drawbacks using existing testing method

