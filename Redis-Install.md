# Redis Installation Process

Download, extract and compile last version of [Redis](http://redis.io/download "Redis"). This is an example with the last version at the moment of this tutorial has write:

```shell
$ sudo apt-get install build-essential
$ wget http://download.redis.io/releases/redis-3.0.7.tar.gz
$ tar xzf redis-3.0.7.tar.gz
$ cd redis-3.0.7
$ make
```

**Note:**
If something goes wrong during installation process, try with this command:

```shell
$ make distclean
```

## Check Redis

The binaries compiled are available under 'src' directory. Run Redis with:

```shell
$ src/redis-server
```

You can interact with Redis using the built-in client:

```
$ src/redis-cli
redis> set foo bar
OK
redis> get foo
"bar"
```

## Automatic start

Open crontab:

```
$ crontab -e
```

Insert the following line:

```
@reboot $HOME/redis-3.0.7/src/redis-server $HOME/redis-3.0.7/redis.conf
```

## Redis Security

The easy way to restrict Redis access only for 'localhost' connections is changing 'bind' parameter on configuration file to this:

```
bind 127.0.0.1
```

**Note:** "Bind" parameter is commented by default. It means Redis accepts all connections.