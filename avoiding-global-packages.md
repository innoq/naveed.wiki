Go expects `GOPATH` to point to a
[system-wide directory](https://golang.org/doc/code.html#Workspaces).

This can be avoided like so:

    $ mkdir -p lib/src
    $ ln -s ../../naveed lib/src/naveed

    $ cat activate
    export GOPATH="`pwd`/lib"

    $ . activate
