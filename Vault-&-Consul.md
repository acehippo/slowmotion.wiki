### setup
```bash
$ docker run -d -p 8200:8200 --hostname vault --name vault --link consul:consul \
  -v $PWD/test.hcl:/config/config.hcl sjourdan/vault server --config=/config/config.hcl

$ docker run -d -p 8400:8400 -p 8500:8500 -p 54:53/udp -h consul-server-node \
  -v /mnt/consul:/data --name consul progrium/consul -server -bootstrap

$ export VAULT_ADDR="http://127.0.0.1:8200"
```

### vault commands
```
$ vault init
$ vault unseal
$ vault auth {token}

$ vault write secret/hello value=world
$ vault read secret/hello
Key             	Value
---             	-----
refresh_interval	2592000
value           	world
```