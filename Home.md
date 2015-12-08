# testIT ResultRepository
testIT ResultRepository is designed to homogenize test results from different sources and formats into a single source of truth for your project's state.

### User Documentation

* [Current](https://github.com/testIT-ResultRepository/resultrepository-core/blob/master/documentation/README.md)

### Execution
Simply execute the ```resultrepository-server-${version}-runnable.jar``` by invoking ```java -jar resultrepository-server-${version}-runnable.jar```. This will start the server. The database will be created in a directory provided by the ```TESTIT_HOME``` environmental variable. If that variable is not set a ```.testit``` directory will be created within your user home directory.
