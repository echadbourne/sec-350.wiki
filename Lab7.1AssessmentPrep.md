Tutorial for installing Nginx:
 - https://ubuntu.com/tutorials/install-and-configure-nginx#1-overview

Tutorial for setting up DHCP on ubuntu:
 - https://idroot.us/set-up-dhcp-server-ubuntu-24-04/

## Initial Setup

Start with the firewall, edge02. I had to add a network interface, connect all of those interfaces to the right network, then go into the box and configure the default password, hostname, and the addresses and descriptions of the network adapters.

I used sections of https://github.com/echadbourne/sec-350/blob/main/fw-configs/assessmentprep/fw01.txt as a referenence