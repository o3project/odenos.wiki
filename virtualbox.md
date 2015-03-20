Running ODENOS in VirtualBox on 32bit Debian Linux
==================================================

Imagine you want to run ODENOS on Windows PC. The easiest way is to run ODENOS on Ubuntu or Debian Linux in VirtualBox.

Although ODENOS can run on 32bit Ubuntu/Debian, the biggest problem is that you cannot install Redis server ver 2.8 by using apt-get. apt-get provides an older version or Redis server.

So you need to compile Redis server manually as follows:

```
Download Redis 2.8 from http://redis.io/download.
$ gunzip redis-2.8.19.tar.gz
$ tar xvf redis-2.8.19.tar
$ cd redis-2.8.19
$ make 32bit
$ make install
$ cd utils
$ ./install_server.sh
```
