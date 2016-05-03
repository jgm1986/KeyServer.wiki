# KeyServer Code Architecture

The source code of the KeyServer has been developed using the following structure since v0.3.0.

```
                          +----------------------+
                          |                      |
                          |  Config. Controller  |
                          |                      |
                          +-----------+----------+
                                      |
                                      |
 +-----------------+      +-----------v----------+      +------------------------------+
 |                 |      |  * KEYSERVER CORE *  |      |                              |
 | User Interface  |      |                      <------> HTTPS Certificate Controller |
 |   Controller    <------>  +----------------+  |      |                              |
 |                 |      |  | Status Monitor |  |      +------------------------------+
 +--------^--------+      |  +----------------+  |
          |               |                      |      +------------------------------+
 +--------v--------+      |  +----------------+  |      |                              |
 |                 |      |  | Check Updates  |  <------>   HTTPS Server Controller    |
 |   Private Key   |      |  +----------------+  |      |                              |
 |     Provider    |      +----------------------+      +-----^----------------+-------+
 |                 |                  |                       |                |
 +-----------------+                  |                       |                |
                                      |                 +-----+------+ +-------v-------+
                          +-----------v----------+      |            | |               |
                          |                      |      |  Security  | | HTTPS Request |
                          | Database Controller  |      | Controller | |   Processor   |
                          |                      |      |            | |               |
                          +----------------------+      +------------+ +---------------+
```