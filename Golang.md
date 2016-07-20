### command
  * go get, install, build

### build
  * using docker
```bash
docker run --rm -v "$PWD":/usr/src/MyApp -v "$GOPATH":/go -w /usr/src/MyApp golang:1.5 bash -c "go get; go build -v"
```

### library
  * mux - URL router & dispatcher
```bash
https://github.com/gorilla/mux.git
```
  * negroni - http middleware
```bash
https://github.com/codegangsta/negroni.git
```
  * logrus - pluggable logging
```bash
https://github.com/Sirupsen/logrus.git
```