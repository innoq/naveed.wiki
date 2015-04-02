assumptions:

* Naveed resides in `~/naveed`
* Go was [installed](https://golang.org/doc/install#tarball_non_standard) to
  `~/go`
* custom `GOPATH` to [avoid global packages](avoiding-global-packages)
* default configuration (host, port etc. as per `naveed.ini`)
* served via reverse proxy (thus internal vs. external host in configuration)

(re)start script:

```bash
#!/usr/bin/env sh

set -e
set -x

export GOROOT="$HOME/go"
export PATH="$PATH:$GOROOT/bin"
export GOPATH="$HOME/naveed/lib"
export NAVEED_USERS_URL="https://example.org/members/"
export NAVEED_USERS_USERNAME="naveed"
export NAVEED_USERS_PASSWORD="S33KR1T"

cd "$HOME/naveed"

kill `cat server.pid` || true
rm server.pid || true

mkdir -p lib/src
ln -s ../../naveed lib/src/naveed || true
go get github.com/gorilla/mux
go get github.com/BurntSushi/toml

mkdir -p dist
go build -o dist/naveed main.go
nohup ./dist/naveed &
echo $! > server.pid
```
