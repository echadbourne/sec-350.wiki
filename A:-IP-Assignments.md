Below find the ip addresses of all of the class vms:
 - DMZ is on a /29 subnet, all others are /24

https://docs.google.com/spreadsheets/d/1QfUMFhFyiDqfvJU24Fav5s71LYY_LKGA/edit?usp=sharing&ouid=108675871640017444027&rtpof=true&sd=true

| Host | Network | IP Address | New Name |
| --- | --- | --- | --- |
| rw01-elizabeth | WAN | 10.0.17.31 | traveler |
| fw01-elizabeth | WAN | 10.0.17.131 | edge01 |
| fw01-elizabeth | DMZ | 172.16.50.2 | edge01 |
| fw01-elizabeth | LAN | 172.16.150.2 | edge01 |
| web01-elizabeth | DMZ | 172.16.50.3 | nginx |
| log01-elizabeth | DMZ (Initially) | 172.16.50.5 | 
| mgmt01-elizabeth | LAN | 172.16.150.10 | [] |
| wks01-elizabeth | LAN | 172.16.150.50 | [] |
| fwmgmt-elizabeth | LAN | 172.16.150.3 | [] |
| fwmgmt-elizabeth | MGMT | 172.16.200.2 | [] |
| mgmt02-elizabet | MGMT | 172.16.200.11 | [] |
| wazuh-elizabeth | MGMT | 172.16.200.10 | [] |
| jump-elizabeth | DMZ | 172.16.50.4 | [] |
| [] | LAN | 172.16.150.4 | dhcp |
