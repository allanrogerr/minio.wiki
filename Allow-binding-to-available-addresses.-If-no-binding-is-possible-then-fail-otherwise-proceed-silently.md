Status: Open

# Pull Request
https://github.com/minio/minio/pull/16388

# Issues
https://github.com/minio/minio/issues/16305

# Steps: Reproduce
Linux version
```
ubuntu@minio:~$ uname -a
Linux minio 5.4.0-136-generic #153-Ubuntu SMP Thu Nov 24 15:59:04 UTC 2022 aarch64 aarch64 aarch64 GNU/Linux
```
go version
```
ubuntu@minio:~/minio$ go version
go version go1.19.4 linux/arm64
```

## Description
Allow binding to available addresses. If no binding is possible then report failure otherwise proceed silently
Fixes: https://github.com/minio/minio/issues/16305

## Motivation and Context
Even though user may not have ipv6 interfaces defined, on lo0 for example ```ifconfig lo0```, dns may be listening ipv6 ```sudo lsof -i :53 -S```. In this case, minio attempts to bind to that unbindable ipv6 address ```[::1]``` and is unable to start. It fails with error:
```
Error: listen tcp [::1]:9000: bind: can't assign requested address (*net.OpError)
```

## How to test this PR?
1. Clone, checkout and build minio:master
```
git clone https://github.com/minio/minio.git
cd minio
git checkout master
go install -v 
```
2. Temporarily delete ipv6 interface from Lo0: 
```
sudo ifconfig lo0 inet6 ::1 delete
```
3. Run minio server with:
```
minio server --address "localhost:9000" --console-address "localhost:9090" <some empty folder>
```
4. Observe failure
```
Error: listen tcp [::1]:9000: bind: can't assign requested address (*net.OpError)
```
5. Pull, checkout and build fix
```
git clone https://github.com/allanrogerr/minio.git
cd minio
git pull --all
git checkout handle-unsupported-ipv6
go install -v 
```
6. Run minio server with:
```
minio server --address "localhost:9000" --console-address "localhost:9090" <some empty folder>
```
7. Observe no failure
8. Revert ipv6 interface from Lo0: 
```
sudo ifconfig lo0 inet6 ::1 add
```
9. Run minio server with:
```
minio server --address "localhost:9000" --console-address "localhost:9090" <some empty folder>
```
10. Observe no failure