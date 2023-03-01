* Replace all usage of application code by own implementation
* Add caching for topology parsing
* Make parts of HealthCheckSpecification to run asynchronously
* Replace helpers with business models
* Get rid of test library package
* Rewrite java classes to groovy
* Unify errors assertions to view `expectedXXXError().equals(actualError)
* Automatic cleanup generation (e.g. method `Flow.create()` must contain call `addCleanup(Flow.safeDelete()`.