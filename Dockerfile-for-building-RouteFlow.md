### Dockerfile for building RouteFlow image
The docker image created is used for launching docker container for building RouteFlow inside it.
- OS - Ubuntu 14.04
- Packages installed - build-essential pkg-config git-core libboost-dev libboost-program-options-dev libboost-thread-dev libboost-filesystem-dev libboost-system-dev libnl-3-dev libnl-route-3-dev python-dev python-pip python-bson pipework
- RouteFlow repository is cloned from here: https://github.com/borntorock/dockerize_routeflow
- Build.sh present inside the dockerize_routeflow/RouteFlow folder is made as an ENTRYPOINT in the Dockerfile
