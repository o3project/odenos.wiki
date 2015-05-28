How to debug ODENOS
========================

Refer to the following debugging tools:

Java
----

- [jconsole](http://docs.oracle.com/javase/8/docs/technotes/guides/management/jconsole.html) for CPU/memory/thread monitoring
- [Remote debug using Eclipse](http://java.dzone.com/articles/how-debug-remote-java-applicat)
- [Memory Analyzer(MAT) for Eclipse](https://eclipse.org/mat/) for memory usage check

Python
------
- [winpdb](http://winpdb.org/) for debugging python like Eclipse remote debugger.

Others
------
- [ODENOS CLI](https://github.com/o3project/odenos/tree/develop/apps/cli) for interactive CRUD operations with ODENOS REST APIs and stress testing.
- Uncomment "monitor" or "monitor.logging" options in etc/odenos.conf.
- [ODENOS monitor](https://github.com/o3project/odenos/tree/develop/apps/monitor) to generate message sequence diagram.
- [Redis CLI](http://redis.io/commands) to check pubsub-related messaging.
- [ZooKeeper CLI](https://cwiki.apache.org/confluence/display/solr/Command+Line+Utilities) for checking statuses of remote objects (RemoteObject).




