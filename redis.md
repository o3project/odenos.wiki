Use of Redis
============

ODENOS uses Redis just for a high-performance pubsub server as a messaging bus.

```
systemmanager        romgr1               romgr2
[ODENOS process 1]   [ODENOS process 2]   [ODENOS process 3]
         |                   |                    |
       --+-------------------+--------------------+--- messaging bus (Redis)

```

Note that messaging within an ODENOS process does not use Redis at all.

If you want to monitor messaging, just uncomment "monitor.logging" in etc/odenos.conf:
```
monitor logging   resttranslator,systemmanager,romgr1,network1 (include object IDs you want to monitor)
```

Or use ODENOS message sequence diagram GUI. Refer to https://github.com/o3project/odenos/tree/develop/apps/monitor

