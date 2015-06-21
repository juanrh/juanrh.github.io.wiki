# Docker on Mac OS
Based on `boot2docker`, that launches a VirtualBox VM acting as the **Docker host** which runs the docker server and the containers. The docker client is Mac OS, that is also the VirtualBox host.  

## Basic commands

 * Start and stop `boot2docker`, i.e. the corresponding VM that runs the Docker host
```
boot2docker start
boot2docker stop
```
 * get docker host IP. `echo $DOCKER_HOST`, if not defined run `eval "$(boot2docker shellinit)"`
 * setup env vars to access the docker server from the docker client `eval "$(boot2docker shellinit)"`. This is a **prerequisite** to interact with the docker server by issuing commands from the terminal

## References
* https://docs.docker.com/installation/mac/
* "The Docker Book" at my Kindle Cloud