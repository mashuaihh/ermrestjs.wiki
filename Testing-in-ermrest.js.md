##ERMrest.js
ERMrest.js is a JS library for REMrest services. It uses container-like objects (Schema, Table, Column...) and puts management methods on them. For example, `Schema.delete()` is used to delete this schema. Detailed can be viewed here: https://github.com/informatics-isi-edu/ermrestjs/wiki/ERMrest-Programmatic-API-Sketch

##What to test
For now, only unit test is used in ermrest.js. Some examples of what might be tested:

1. Objects shall be created correctly. 

  - According to API, `delete()` method is expected to be defined on `Schema` object.

2. Methods shall generate correct URI path.
  - There is a `Schema` object with URI `https://dev.isrd.isi.edu/ermrest/catalog/1/schema/legacy`. When it is used to retrieve a `Table` object (using `Schema.getTable(‘dataset’)`), the `Table` object should initialize its URI to be `https://dev.misd.isi.edu/ermrest/catalog/1/schema/legacy/table/dataset`.
