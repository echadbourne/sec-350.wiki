## Setting up Mgmt

Set the hostname, make a new sudo user, reset the champuser password, set the network configuration with netplan

My netplan can be found below:

![image](https://github.com/user-attachments/assets/117b3823-5b8d-4c2f-99aa-8568940f8b02)

Then on the firewall configure the nat rule:

![image](https://github.com/user-attachments/assets/c6c2aed9-d837-46e0-8a27-09171a285300)

And the DNS Forwarding

![image](https://github.com/user-attachments/assets/f009f8b9-9f19-4706-b949-18a6b6a52b5d)

I then set up chrome remote desktop. To do this I navigated to the remote desktop page, downloaded the package, and used `sudo dpkg -i [name]` to unzip and run the file. Then I finished the setup via ssh and set a pin. If you need to fix the dpkg install, use `sudo apt --fix broken install`

> Another command that might work in this situation is `tar -xzvf`

## Creating a custom conf file for log01

Re-comment the indicated modules:

![image](https://github.com/user-attachments/assets/49d43436-297a-44bf-8115-28d9c2edb227)

Navigate to the directory `/etc/rsyslog.d` and get the new config file:
 - `sudo wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf`

`sudo systemctl restart rsyslog` then cat the new file `cat 03-sec350.conf`

Create a mew log on web01 with `logger -t SEC350 Testing Web01>log01 custom rsyslog configuration` then find the log, as shown below:

![image](https://github.com/user-attachments/assets/59cb4a72-ba47-4394-8d4c-bf2ecb9f083f)

Then, on **WEB01** change the configuration file to add a new line, as shown

> Make sure to not do this on log01 as it can create a logging loop
> This is how you add authpriv logging to most of the linux distros we are using

![image](https://github.com/user-attachments/assets/aa4cfcdf-f9e0-4117-b1a1-be7904f0d5df)

Restart rsyslog and generate some failed password logs by sshing from rw01, they will appear as below:

![image](https://github.com/user-attachments/assets/4ced177e-1460-4629-8fd2-efec5fea9e47)

## Fixing Tree

The repo for yum was broken and needed to be fixed. 

In order to do this I made a backup of the existing repo:
 - `sudo mv /etc/yum.repos.d/CentOS-Base.repo /etc/yum.repos.d/CentOS-Base.repo.bak`

Then created a new repo file: `sudo nano /etc/yum.repos.d/CentOS-Base.repo` With the following content:

![image](https://github.com/user-attachments/assets/97c09841-d846-4e38-8bd6-86ce338ef266)

Cleaned and created a new cache with:
 - `sudo yum clean all`
 - `sudo yum makecache`

Then finally: `sudo yum install -y tree`

## SSH key

If you wanted to set up an ssh key to streamline connections between computers in the network, this is how you can do it

log into mgmt01:
 - `ssh adminuser@172.16.150.10`
 - `ssh-keygen -t rsa` - generate a key

Copy the public key to log01:
 - `ssh-copy-id echadbourne@172.16.50.5`

Verify the key is in authorized keys on log01:
 - `ssh echadbourne@172.16.50.5`
 - `cat ~/.ssh/authorized_keys`

![image](https://github.com/user-attachments/assets/7cf1c3e8-4c3a-45a5-a8f0-e6795bfc725c)
