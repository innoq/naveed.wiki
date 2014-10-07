----

**NOTE:**

This doesn't actually seem to work, as Go somehow ends up complaining about
circular imports.

----

Go expects `GOPATH` to point to a
[system-wide directory](https://golang.org/doc/code.html#Workspaces).

This can be avoided like so:

    $ mkdir lib src
    $ ln -s ../ src/naveed

    $ cat activate
    cwd="`pwd`"
    export GOPATH="$cwd:$cwd/lib"

    $ . activate
