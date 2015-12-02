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
* **-g** : apply path to use as the root of the Docker runtime. Default is /var/lib/docker. This path will consume a lot of disk space. If your disk where /var/lib/docker is located is not large, you can change it by applying this options
* **-l** : set the logging level. Default is info. Docker log in Ubuntu using upstart is at `/var/log/upstart/docker.log`. If log is too verbose, the Docker log file will so consume a lot of space. We can change it to warn lest disk run out of space.

### step 2 building a Docker with rDSN installed on it
Docker using `Dockerfile` to tell you how a Docker image is built. We can build our own Docker image with just a customized Dockerfile.
```sh
FROM ubuntu:14.04

RUN apt-get update && apt-get install -y --no-install-recommends \
		build-essential \
		cmake \
		git \
		php5-cli \
		libaio-dev \
		libboost-all-dev \
		ca-certificates \
        grep \
	&& rm -rf /var/lib/apt/lists/*

RUN useradd -d /home/rdsn -s /bin/bash rdsn
RUN mkdir /home/rdsn 
COPY bash_profile /home/rdsn/.bash_profile
COPY bashrc /home/rdsn/.bashrc
RUN chown -R rdsn:rdsn /home/rdsn
COPY rdsn_build.sh /usr/local/bin/
RUN chmod a+x /usr/local/bin/rdsn_build.sh

USER rdsn
WORKDIR /home/rdsn
ENV HOME /home/rdsn
RUN rdsn_build.sh
```
`Dockerfile` is like a script showing how to building a Docker Image. As Docker image is a layered filesystem, it can be built upon some famous image like `Ubuntu`. In our case, we use `Ubuntu:14.04` which is a Docker Image you can find on `Docker Hub`.

In the `Dockerfile`, we install necessary package and add environment for a  newly-added user `rdsn`. Finally, we run a script `rdsn-build.sh` to build and install `rDSN` from source code.

Here is the `rdsn_build.sh`

```sh
#!/bin/bash
set -e
git clone https://github.com/Microsoft/rDSN.git 
cd rDSN 
mkdir mybuilddir 
cd mybuilddir 
cmake .. -DCMAKE_INSTALL_PREFIX=/home/rdsn 
make -j $(grep -c ^processor /proc/cpuinfo) 
make install
```
In the script, we just follow the build commands from installation tutorial. For the record, we install `/home/rdsn` in the Docker image.

After a brief introduction of involved scripts, we just go to source code root directory and run command below:

`sudo docker build -t rdsn-dev deploy/docker`

If you don't want put `sudo` before a command whenever you use a `docker` command. Just add your username to the group `docker`.

## Building counter Docker Image and running it.
### step 1 

