### Dockerfile for bX containers
Dockerfile present in the b1, b2 folder is used for launching the b1 and b2 containers.
- OS - Ubuntu 14.04
- Packages installed - quagga libboost-thread-dev libboost-system-dev libboost-filesystem-dev libboost-program-options-dev rsyslog vlan tcpdump


### Dockerfile for rfvm1 container
Dockerfile present in the rfvm1 folder is used for launching the rfvm1 container only with all the required settings configured inside the docker image itself. 
- OS - Ubuntu 14.04
- Packages installed - quagga libboost-thread-dev libboost-system-dev libboost-filesystem-dev libboost-program-options-dev rsyslog vlan tcpdump
- Settings configured - /etc/network/interfaces, /etc/quagga/daemons, /etc/quagga/debian.conf, /etc/sysctl.conf
- Added run_rfclient.sh script file inside the /usr/sbin folder and provided executable permissions
- Created rfclient folder inside the /etc folder and copied the rfclient executable from the build folder inside the /etc/rfclient.


### Dockerfile for rfvmX containers
Dockefile present in the rfvmA folder is used for launching the rfvmA, rfvmB, rfvmC and rfvmD containers.  
- OS - Ubuntu 14.04
- Packages installed - quagga libboost-thread-dev libboost-system-dev libboost-filesystem-dev libboost-program-options-dev rsyslog vlan tcpdump
- Settings configured - /etc/quagga/daemons, /etc/quagga/debian.conf, /etc/sysctl.conf
- Added run_rfclient.sh script file inside the /usr/sbin folder and provided executable permissions
- Created rfclient folder inside the /etc folder and copied the rfclient executable from the build folder inside the /etc/rfclient.


### Create file for launching docker containers
The create file is used for installing docker on the system, built docker images (named routeflow/bx, routeflow/rfvmy and routeflow/rfvmx) and launches the docker containers (b1, b2, rfvm1, rfvmA, rfvmB, rfvmC, rfvmD) to be used for rftest1 and rftest2.


