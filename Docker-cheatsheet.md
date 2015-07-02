# Docker on Mac OS
Based on `boot2docker`, that launches a VirtualBox VM acting as the **Docker host** which runs the docker server and the containers. The docker client is Mac OS, that is also the VirtualBox host.  

## Installation
The [official instructions](https://docs.docker.com/installation/mac/) for MacOS work ok at the beginning, but after the first stop of the docker host running in virtual box with `boot2docker stop` then the docker client is not able anymore to connect to the docker server. The problem seems to be that the VirtualBox VM changes its IP on restart, and then the docker client cannot access the docker server running in the VM due to a certificate issue. 

```
 $ docker version
Client version: 1.7.0
Client API version: 1.19
Go version (client): go1.4.2
Git commit (client): 0baf609
OS/Arch (client): darwin/amd64
An error occurred trying to connect: Get https://192.168.59.103:2376/v1.19/version: x509: certificate is valid for 127.0.0.1, 10.0.2.15, not 192.168.59.103
```

Now I'm trying **Kitematic** instead of boot2docker as suggested in the official installation instructions. Download [Kitematic](https://kitematic.com/download/), copy it to the Dock and run it. That creates a VirtualBox VM called "dev"

 - go to the Kitematic settings pressing the engine button at the bottom of the screen and select "Shut Down Linux VM on closing Kitematic". That shutdowns the VirtualBox VM when Kitematic is closed. That is important to be able to try our setting without trying to restart our computer, as otherwise Kitematic would leave the VM running all the time. That could be a good option when the devel environment is stabilized later
 - press "**Docker CLI**" at the bottom of the screen to launch a terminal where the `docker` command can be executed as a docker client to access the docker server running in the docker host. If we move the cursor up we can see that it just launches bash with some env variables like `DOCKER_HOST` set to suitable values

```
$ bash -c "export PATH='/Users/juanrh/Downloads/Kitematic (Beta).app/Contents/Resources/resources:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin' 
  && clear 
  && DOCKER_HOST=tcp://192.168.99.100:2376 
     DOCKER_CERT_PATH=/Users/juanrh/.docker/machine/machines/dev 
     DOCKER_TLS_VERIFY=1 /bin/bash"
```

 - also note that we can use the virtual box setting to increase the resources (memory, cpu) for the VirtualBox VM for the Docker host. That VM is called "dev"

## Basic commands
### For `boot2docker`
 * Start and stop `boot2docker`, i.e. the corresponding VM that runs the Docker host
```
boot2docker start
boot2docker stop
```
 * get docker host IP. `echo $DOCKER_HOST`, if not defined run `eval "$(boot2docker shellinit)"`
 * setup env vars to access the docker server from the docker client `eval "$(boot2docker shellinit)"`. This is a **prerequisite** to interact with the docker server by issuing commands from the terminal

### For `docker` used as client
Note with Kitematic we don't have to handle the docker host anymore, but have to run the client using the "Docker CLI" button in the Kitematic GUI. 

 * Check docker is running ok: `docker version`: minimum check that everything is working ok, as it checks the connection from client to server
 * System info: `docker info`, shows memory and cpu of the machine running the docker server. With Kitematic this is also the VM running in VirtualBox, aka the Docker host. Note Kitematic is running boot2docker under the hood
 * Get IP of the docker server: `docker-machine env dev`, more on this [here](https://github.com/kitematic/kitematic/issues/345)
 * Launch a container: `docker run`. The new container appears in Kitematic
   - `docker run -d -P --name web nginx`: `-d` for a daemon container that runs in the background, `-P` to publish the ports to the host running virtualbox, `--name web` gives it a logical name, `nginx` is the name of the docker image to run
   - `docker run -i -t ubuntu /bin/bash`: `-i` to keep STDIN open from the container, `-t` to assign a pseudo-tty to the container, together with `-i` provides an interactive shell with the container, `ubuntu` is the name of the docker image to run, and `/bin/bash` is the command that will be executed on container startup
 * Show running containers: `docker ps`
 * Show all containers: `docker ps -a`
 * Show ports of a container: `docker port <container>`, e.g. `docker port web`. In the example above for running ngix
```bash
bash-3.2$ docker port web
443/tcp -> 0.0.0.0:32768
80/tcp -> 0.0.0.0:32769
```
   together with `docker-machine env dev` returning `DOCKER_HOST="tcp://192.168.99.100:2376"`, implies that nginx is serving http at ```http://192.168.99.100:32769/```
 * Stop a container: `docker stop <container>`, e.g. `docker stop web`. The status of the container changes in Kitematic
 * Delete a container: `docker rm <container>`, e.g. `docker rm web`. The container disappears from Kitematic. A list of container ids can be passed 
 * Delete image from local: `docker rmi <image id>`, use `docker images` to get the list of images

## References
* https://docs.docker.com/installation/mac/
* "The Docker Book" at my Kindle Cloud