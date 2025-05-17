# Software

- **[libev homepage](https://software.schmorp.de/pkg/libev.html)**

# Documentation

- [libev - a high performance full-featured event loop written in C](./ev(3))

# Related Content

- [Bert Hubert: On Linux vDSO and clock_gettime sometimes being slow](https://berthub.eu/articles/posts/on-linux-vdso-and-clockgettime/)
    - Context: libev support for `clock_gettime` via syscall
- [FreshPorts: `devel/libinotify`, Kevent based inotify compatible library](https://www.freshports.org/devel/libinotify/)
    - Context: Provides inotify on FreeBSD hosts
- [What is gevent?](https://www.gevent.org/)
    - Context: libev in applications (Python)

# Building with cmake

To Do: Documentation

## Building as a vendored library

To Do: Documentation

# Developer Docs

This repository was created locally from [libev CVS](https://software.schmorp.de/pkg/libev.html) with [git-cvsimport(1)](https://git-scm.com/docs/git-cvsimport) 

```sh
git cvsimport -d :pserver:anonymous@cvs.schmorp.de/schmorpforge -r schmorp-cvs -o main libev
```
This source code is published in this repository, under the [`main` branch](https://github.com/cppxpy/libev/tree/main).

Subsequently, a [`cmake` branch](https://github.com/cppxpy/libev/tree/cmake) was created, for publishing an unofficial CMake port of libev.m4. This is now the default branch for this repository.