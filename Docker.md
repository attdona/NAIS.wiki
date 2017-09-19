Create the docker image
=======================  

    > docker build --rm -t nais .

If you are behind a proxy: 

    > docker build --build-arg https_proxy=http://<ip>:3128 --build-arg http_proxy=http://<ip>:3128 --rm -t nais .

Start
=====
    > docker run --sysctl net.ipv6.conf.all.disable_ipv6=0 --net=host nais

sysctl option is (probably) needed for a bug, see for example:

https://askubuntu.com/questions/903104/docker-network-host-in-xenial-disables-ipv6-on-system
https://github.com/moby/moby/issues/32433


