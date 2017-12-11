## Target
* Build and push Docker images based on Linux and Windows.

## Supported Microservices
* Metadata - [repo](https://github.com/rancher/rancher-metadata)
* DNS - [repo](https://github.com/rancher/rancher-dns)

## Requirement
* A local Linux VM with Docker server. The Docker client on your OS will connect to the Docker server on Linux by default. Docker version for client and server should be greater than 1.12.
* Windows host with Docker. Docker version should be greater than 1.12.2
* The Windows host should allow port 2375 in firewall(Can just disable Windows firewall by `netsh advfirewall set allprofile state off`).
* Docker service in Windows host should listen port 2375 by changing Docker configuration of `c:\programdata\docker\config\daemon.json`. Set content `{"hosts":["tcp://0.0.0.0:2375","npipe://"]}` in it.

## Step to build
1. Check docker version
Use command `docker version` with following output.
```
Client:
 Version:      1.12.3
 API version:  1.24
 Go version:   go1.6.3
 Git commit:   6b644ec
 Built:        Wed Oct 26 23:26:11 2016
 OS/Arch:      darwin/amd64

Server:
 Version:      1.12.3
 API version:  1.24
 Go version:   go1.6.3
 Git commit:   6b644ec
 Built:        Wed Oct 26 23:26:11 2016
 OS/Arch:      linux/amd64
```
The server's and client's version should be greater than 1.12 and API version should be greater than 1.24. The OS of server must be Linux.

2. Set environment `WINDOWS_DOCKER_HOST` by `export WINDOWS_DOCKER_HOST=<windows-host-ip>`.

3. Run `tag-and-build.sh` script or `CROSS=1 make` command in the root directory of micro-service repo.

4. The dapper will build the binaries of micro-services, build the Linux image with Docker on local Linux VM and build the Windows image with Docker on Windows host.

5. Push the Linux image with cmd `docker push <micro-service-image-name>`.

6. Push the Windows image with cmd `DOCKER_HOST=tcp://<windows-host-ip>:2375 DOCKER_TLS_VERIFY="" docker push <micro-service-image-name>`.

7. Congratulations! You have built and push your Rancher windows micro-service.