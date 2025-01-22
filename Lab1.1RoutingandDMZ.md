## RW01

To start with, I reset the champuser password to one I know well, and created a new user called "echadbourne" with a separate password. I then gave this new user sudo permissions with `sudo usermod -aG sudo echadbourne`

I also updated the hostname to rw01-elizabeth with `sudo hostnamectl set-hostname rw01-elizabeth`

Then I set the ip address to 10.0.17.31 with a gateway and dns of 10.0.17.2 (I accidently typed 10.0.17.21 initially, caught it immediately, went to fix it, and the vm won't accept the new ip address so I restarted)

After the restart things were working well, and I could access the internet, so thats is for the rw01 setup

### Networking and access to the DMZ

Once I set up the web server I needed to use `netplan` to properly configure the networking information and routing to web01 in dmz. It took a few tries, but this is the netplan yaml I settled on (with indentation of 2 spaces)

![image](https://github.com/user-attachments/assets/aa4010aa-e24e-4768-bb9b-55ea82f65a68)

To apply this netplan I used `sudo netplan apply` and then I could access both the worldwide internet and my web server

![image](https://github.com/user-attachments/assets/92f86a9f-02b8-4894-a507-edbcf36f7cb6)

## FW01

To begin with, I set the hostname of the firewall with `set system host-name [name]`, as seen below

![image](https://github.com/user-attachments/assets/369fb936-f830-47b2-bce5-4574f308e782)

You can check the status of interfaces with `show interfaces`, and in the initial setup you want to make sure there are no dhcp assignments. If there are any, make sure to delete them:
 - `delete interfaces ethernet [interface name] address dhcp` (then `commit` and `save`)

I didn't have any dhcp interfaces, so I moved on

Make sure to set interface descriptions with `set interfaces ethernet [interface name] description [description]`

![image](https://github.com/user-attachments/assets/6e9b0c27-eec4-4e5f-9170-a1406332c0de)

Then set the interface ip addresses with `set interfaces ethernet eth[x] address [address]/[mask]`

![image](https://github.com/user-attachments/assets/c9219a4f-9dca-4013-ae10-064b2f9c8094)

### Gateway and DNS

Set the default gateway and DNS server to the WAN gateway, 10.0.17.2
 - `set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`
 - `set system name-server 10.0.17.2`

Commit + save

### Configuring for NAT and DNS Forwarding

Configure a ruleset to set up ip masquerading from anything on the 172.16.50.0/29 network:
 - `set nat source rule 10 description "NAT FROM DMZ to WAN"`
 - `set nat source rule 10 outbound-interface eth0` - sets it to the wan interface, so anything going out from that interface applies
 - `set nat source rule 10 source address 172.16.50.0/29` - defines it for this network
 - `set nat source rule 10 translation address masquerade` - set the address scheme to masquerade

## Web01

I set the ip information according to [[IP Assignments|A: IP Assignments]] using the `nmtui` tool, then created an "echadbourne" user and added it to the wheel group. I referenced the specifics for this from one of my old labs, found [here](https://github.com/echadbourne/ChadbourneSYS-255/wiki/Lab03Linux)

Setting up the dns forwarding (on the firewall)

![image](https://github.com/user-attachments/assets/6a252714-bb07-472c-a384-1aecd2087b4e)

### Installing httpd:

`sudo yum install httpd`

Then set up the firewall to allow http and https:
 - `sudo firewall-cmd --add-service=http --permanent`
 - `sudo firewall-cmd --add-service=https --permanent`
 - `sudo firewall-cmd --reload`

Then start the httpd service: `sudo systemctl start httpd`

![image](https://github.com/user-attachments/assets/2911b0ef-41dd-4ff1-8431-618bce92c0f8)

### Logging

I needed to install rsyslog on web01 with `sudo yum install rsyslog`

And I created the file `/etc/rsyslog.d/sec350.conf` with the following contents:

![image](https://github.com/user-attachments/assets/da1ccef9-1c6b-4473-bb23-5b1effa0c008)

> This means the following:
> user=syslog facility
> notice=syslog priority
> @=UDP, @@ means TCP, so we are only going to send UDP
> 172.16.50.5=Remote Syslog Server

To test logging, on log01 do `sudo tail -f /var/log/messages`, and on the web01 use the local logging tool to send a message via logs, like so:
 - `logger -t test TESTFROMWEB01TOLOG01`

This is how the logs appear on Log01

![image](https://github.com/user-attachments/assets/7eec38d7-6b42-4860-9e7e-3c26f2d7385e)

## Log01

I used the same methods to set up the ip and hostname information for log01 according to [[IP Assignments|A: IP Assignments]] and for setting up my "echadbourne" user

![image](https://github.com/user-attachments/assets/1530bde2-74ad-4723-9c8d-e206a682727d)

![image](https://github.com/user-attachments/assets/afd67a7d-97a2-4903-b3e8-b0f3f8d316f4)

I checked the status of `rsyslog` with `systemctl status rsyslog` and it was installed and running 

![image](https://github.com/user-attachments/assets/36318b88-e29d-4c53-b116-0b6de70e3949)

I then permanently added ports 514 for tcp and udp to the firewall with:
 - `sudo firewall-cmd --permanent --add-port=514/tcp`
 - `sudo firewall-cmd --permanent --add-port=514/udp`
 - `sudo firewall-cmd --reload`

> Note: you can check the current firewall rules with `sudo firewall-cmd --list-all`
> 
> ![image](https://github.com/user-attachments/assets/9258bf2d-ae46-4498-b29f-7a35a7a49f6b)

Them uncomment the lines under "Provides UDP syslog reception" and "Provides TCP syslog reception" in the file `/ect/rsyslog`

![image](https://github.com/user-attachments/assets/dc99c38b-3d35-49cd-9192-f0a02d504801)

And restart the rsyslog service with `sudo systemctl restart rsyslog`

Verify that log01 is listening on the appropriate ports with `netstat -tupan | grep 514`

![image](https://github.com/user-attachments/assets/7f6a0c34-92ab-45ac-af1a-9fd1298e50a1)
