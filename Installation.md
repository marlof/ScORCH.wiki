# Quick Latest Install
This will install the latest version (released or otherwise) into the current directory:

    wget http://www.autoscorch.com/downloads/install && chmod a+x install && ./install

# Normal Installation
ScOrch is designed to be used as a team collaboration tool. As such it should be installed under a common directory with group read and execute permissions and owned by a system account. It can also be installed by each user under their home directory if required, or can use private job directories or private plugin directories with a private or group scorch. The combinations offer a lot of flexibility. 
 
The open source version, is a single script with the simplified functions embedded and reduced comments.
The enterprise version is a tar file that contains scorch, license details and the functions directory with commented functions.

Bash version 4 minimum is assumed.

In its simplest form, the following can be used to install and run ScOrch directly into a bash shell (be it in docker or on Bash for Windows)


    mkdir /tmp/scorch
    curl -o /tmp/scorch/scorch.tar http://autoscorch.com/downloads/escorch.1.53.4.tar
    cd /tmp/scorch
    chmod 755 obrar
    tar xf scorch.tar
    export PATH=${PATH}:/tmp/scorch
    ./scorch -install

ScOrch was written and tested in 
* bash 4.2.46(1) on CentOS 64-bit Linux 7,  installed on VMWare Player 7.1.2 and OpenBox 5.0.10 under Windows 10.
* bash 4.2.46(2) on Centos 64-bit Linux 7.4.1708, under docker 18.06.1-ce-win73
* bash 4.3.48(1) on Ubuntu 64-bit 16.04.4 LTS, under Ubuntu for Windows


# Docker
To build an image from the Dockerfile

    docker build --network=host -f Dockerfile-0.1 -t webmarcit/scorch:latest .

To run a container with the image

    docker run --rm -i --net=host webmarcit/scorch-demo:latest

To enter the container and execute scorch inside of it

    x=$(docker ps | grep "scorch-demo" | cut -d" " -f1)
    docker exec -it $x ./scorch'

To stop the container

    docker stop $x