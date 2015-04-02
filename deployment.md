assumptions:

* Naveed resides in `~/naveed`
* Go was [installed](https://golang.org/doc/install#tarball_non_standard) to
  `~/go`
* custom `GOPATH` to [avoid global packages](avoiding-global-packages)
* served via reverse proxy (thus internal vs. external)
* internal host is `127.0.0.1`
* internal port is `8085`
* Naveed is mounted at `/naveed`
* external host is https://example.org

(re)start script:

```bash
#!/usr/bin/env sh

set -e
set -x

export GOROOT="$HOME/go"
export PATH="$PATH:$GOROOT/bin"
export GOPATH="$HOME/naveed/lib"
export NAVEED_HOST="127.0.0.1"
export NAVEED_PORT=8085
export NAVEED_PATH_PREFIX="/naveed"
export NAVEED_ROOT_URL="https://example.org/naveed/"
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
