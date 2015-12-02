# Building counter Docker Image and running it.
## Building Docker Image with rDSN installed on it
(All steps have been tested successfully on Ubuntu 14.04)
### step 1 install Docker engine
Since Docker engine we need is not in Ubuntu official repos, you can run following scripts as root user to install Docker engine and start Docker daemon:
```sh
#!/bin/bash
set -e 

apt-key adv --keyserver hkp://pgp.mit.edu:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D

echo "# Ubuntu Trusty" > /etc/apt/sources.list.d/docker.list
echo "deb https://apt.dockerproject.org/repo ubuntu-trusty main" >> /etc/apt/sources.list.d/docker.list

apt-get update

apt-get purge lxc-docker*

apt-get install docker-engine

echo "DOCKER_OPTS=\"-g /mnt/ssd/docker -l warn\"" >> /etc/default/docker

service docker restart

ps aux | grep docker

```
`DOCKER_OPTS` we apply in the scripts are:
* -g apply path to use as the root of the Docker runtime. Default is /var/lib/docker. This path will consume a lot of disk space. If your disk where /var/lib/docker is located is not large, you can change it by applying this options
* -l set the logging level. Default is info. Docker log in Ubuntu using upstart is at `/var/log/upstart/docker.log`. If log is too verbose, the Docker log file will so consume a lot of space. We can change it to warn lest disk run out of space.

