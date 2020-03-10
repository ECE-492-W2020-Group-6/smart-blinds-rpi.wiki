# Introduction

Docker has a new experimental cli plugin called [buildx](https://github.com/docker/buildx) that allows building and running Docker images for multiple CPU architectures (ex. ARM and amd64). This process works by basically running the docker image's host process using QEMU in user mode which translates system calls from the docker image's CPU architecture (ex. ARMv7) to the host's system CPU architecture (ex. amd64). This is much faster than creating a VM using QEMU since no virtual hardware needs to be reserved and emulated.

# Configuring Dependencies

Note these instructions won't work in WSL (see this [article](https://askubuntu.com/questions/1049852/how-to-solve-system-has-not-been-booted-with-systemd-as-init-system-pid-1) for why). So go to the Windows installation instructions in this Wiki, follow them, and then use git bash to run the bash scripts.

## Linux

### Install QEMU:

Install the latest qemu from your distros package manager.

Ubuntu:
```
sudo apt-get install qemu qemu-system-arm qemu-user qemu-user-static
```

OpenSUSE:
```
sudo zypper in qemu qemu-arm qemu-linux-user
```

### Install Docker

We need Docker 19.03+ to properly use docker buildx which is an experimental cli extension for docker that can allow us to easily build and run arm images. You can skip this step if you have the latest docker.

Ubuntu:
```
sudo apt-get update

sudo apt-get install -y \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"

sudo apt-get update

sudo apt-get install docker-ce docker-ce-cli containerd.io
```

OpenSUSE:
```
sudo zypper in docker
```

### Setup User Groups for Docker

```
sudo groupadd docker && sudo usermod -aG docker $(USER)
```

### Setup system services:

```
sudo systemctl enable docker && sudo systemctl start docker
```

### Verify that docker works:

```
docker run hello-world
```

### Install docker buildx

#### Installation using bash script (recommended)

A bash script is provided in this repo that install and configures docker buildx for Linux systems.

Run from root of the repo:

`./install-docker-buildx.sh`

#### Manual installation

Alternately, if the script doesn't work, you can try manual installation.

Install docker buildx:

```
mkdir -p ~/.docker/cli-plugins/
wget -O ~/.docker/cli-plugins/docker-buildx  https://github.com/docker/buildx/releases/download/v0.3.1/buildx-v0.3.1.linux-amd64
chmod a+x ~/.docker/cli-plugins/docker-buildx
```

Allow host CPU to run ARM executables:

`docker run --rm --privileged docker/binfmt:820fdd95a9972a5308930a2bdfb8573dd4447ad3`

Note: this is not persisted across reboots, so it would be a good idea to add this command to your .bashrc or .profile or something to make sure it happens when your shell starts up.

Verify ARM executables can be emulated on x86 machines:

`head -n 1 /proc/sys/fs/binfmt_misc/qemu-aarch64`

This should be the output:

`enabled`

Might be a good idea to restart docker

`sudo systemctl restart docker`

## Windows

### Install Docker Desktop

First, install the latest [Docker Desktop](https://www.docker.com/products/docker-desktop) if you don't have it already. Docker Desktop should have QEMU installed and configured.

### Switch Docker Desktop to Edge Release

buildx is already bundled with Docker Desktop but its disabled by default. Switching to the edge release allows use of experimental features such as buildx. 

First, open the preferences from the system tray and then switch to the edge release.

![](https://i2.wp.com/www.docker.com/blog/wp-content/uploads/engineering/2019/04/Screen-Shot-2019-04-27-at-10.23.49-AM.png?resize=1292%2C660&ssl=1)

Verify you have version 2.0.4.0 (33772)+ by opening the “About Docker Desktop” in the drop down:

![](https://i0.wp.com/www.docker.com/blog/wp-content/uploads/engineering/2019/04/desktop_about.png?resize=624%2C458&ssl=1)

# Building docker images

## Linux

### Using bash script (recommended)

A bash script is provided which will build the docker images needed for this repo for you:

`./docker-build.sh`

### Manually

#### Create docker buildx instance

We need to create a builder instance to run ARM containers.

```
docker buildx create --name mybuilder
docker buildx use mybuilder
docker buildx inspect --bootstrap
```

This should be the output of the final command:

```
[+] Building 13.9s (1/1) FINISHED                                                                                                                                                             
 => [internal] booting buildkit                                                                                                                                                         13.9s
 => => pulling image moby/buildkit:buildx-stable-1                                                                                                                                      13.0s
 => => creating container buildx_buildkit_mybuilder0                                                                                                                                     0.9s
Name:   mybuilder
Driver: docker-container

Nodes:
Name:      mybuilder0
Endpoint:  unix:///var/run/docker.sock
Status:    running
Platforms: linux/amd64, linux/arm64, linux/ppc64le, linux/s390x, linux/386, linux/arm/v7, linux/arm/v6
```

#### Build Images

Set package registery and image names+tags:
```
GH_PKG_ROOT=docker.pkg.github.com/ece-492-w2020-group-6/smart-blinds-rpi
BUILD_STAGE_IMAGE=$GH_PKG_ROOT/rpi:build-stage
RPI_IMAGE=$GH_PKG_ROOT/rpi:latest
```

Pull docker images
```
docker pull $BUILD_STAGE_IMAGE
docker pull $RPI_IMAGE
```

Build docker images:
```
# Build the build stage image:
docker buildx build --platform linux/arm/v7 --load --target build-image \
    --cache-from=$BUILD_STAGE_IMAGE \
    --tag $BUILD_STAGE_IMAGE .

# Build the runtime stage image:
docker buildx build --platform linux/arm/v7 --load --target runtime-image \
    --cache-from=$BUILD_STAGE_IMAGE \
    --cache-from=$RPI_IMAGE \
    --tag $RPI_IMAGE .

```

## Windows

See the manual instructions for building docker images on Linux. Should be similar for Windows. Feel free to write a Powershell script to automate this.

# Running unit tests

Unit tests can be run from a new container built from the previously built images.

## Linux

### Using bash script (recommended)

`./run-tests`

### Manually

```
# Run unit tests in container and exit
docker run --rm $RPI_IMAGE python3 -m pytest
```

## Windows

See the manual instructions for running unit tests on Linux. Should be similar for Windows. Feel free to write a Powershell script to automate this.

# Running an interactive process

The container containing the raspberry pi code can be run as a daemon. Then, a bash session can be executed inside the container as a new process (ie. killing the bash process doesn't stop the container). This is potentially useful for debugging the application.

## Linux

### Using a bash script (recommended)

`./run-interactive.sh`

### Manually

Run image in daemon mode:
`docker run -it -d --name rpi-code $RPI_IMAGE
`

Execute shell in container:
`docker exec -it rpi-code /bin/bash`

Cleanup container:
```
docker stop rpi-code
docker rm rpi-code
```

## Windows

See the manual instructions for running the interactive bash session on Linux. Should be similar for Windows. Feel free to write a Powershell script to automate this.

# References and Documentation
- https://www.docker.com/blog/multi-arch-images/
- https://community.arm.com/developer/tools-software/tools/b/tools-software-ides-blog/posts/getting-started-with-docker-for-arm-on-linux
- https://github.com/docker/buildx
- https://docs.docker.com/buildx/working-with-buildx/
