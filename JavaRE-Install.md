# How to install Oracle Java 8 (JRE) on Ubuntu?

The easy way to install Oracle Java JRE 8 on your system is using the following commands:

```
$ sudo add-apt-repository ppa:webupd8team/java
$ sudo apt-get update
$ sudo apt-get install oracle-java8-installer
```

Please test your installation using this command:

```
$ java -version
```

If all works correctly, you should visualize something like this:

```
Java(TM) SE Runtime Environment (build 1.8.0_60-b27)
Java HotSpot(TM) 64-Bit Server VM (build 25.60-b23, mixed mode)
```