# Firewall01

I figured out the syntax using this:

![image](https://github.com/user-attachments/assets/1a9ff357-bd80-465f-ba3c-db9c9bbd6f4d)

![image](https://github.com/user-attachments/assets/8eb119a7-5981-487c-8679-4295ada0daa6)

Basically you are writing things to a configuration file using commands, such as `set firewall name WAN-to-DMZ rule 10 destination port 80` inserts "port 80" into the destination configuration of rule 10 for the firewall name WAN-to-DMZ, as shown in the screenshots. As such, this lab will mostly just be screenshots of the final configuration and not the commands, since that's faster.

You can also check configuration changes before committing and saving:

![image](https://github.com/user-attachments/assets/9b570514-bf57-4a45-8972-47cc60b69ea0)

## WAN/DMZ connections

Rules for allowing only web01 website to the internet

![image](https://github.com/user-attachments/assets/3f75bba5-5f79-448d-926c-cffc8008c94b)


![image](https://github.com/user-attachments/assets/86c87877-fb58-40c5-885e-1fe5da4d757d)

Rule 1 allowing established connections to continue

![image](https://github.com/user-attachments/assets/e104dc18-692e-49eb-aa97-b82a5bb4980d)

## LAN/DMZ Connections

Zone Policies

![image](https://github.com/user-attachments/assets/44945a0f-b464-4095-ac64-d720c11e352f)

Rules for allowing wazuh messages from the agent to the server

![image](https://github.com/user-attachments/assets/5665d18b-3aa2-4267-90c7-1ad43dc09d68)

Rule 1 allowing established connections to continue

Reference wazuh setup to set the following ports in the firewall:
 - 80/tcp LAN to web01
 - 22/tcp mgmt01 to DMZ

To start with I made a new rule for http communication from LAN to web01, defining the address 172.16.150.2 and port 80 (those of the web server and http) to be allowed in the firewall

![image](https://github.com/user-attachments/assets/494419f3-8dde-4cac-aa2c-9f2adf5fe2a0)

> Turns out I made a little mistake on rule 10, I put the address 172.16.150.2 instead of 172.16.50.3, in order to fix this I "deleted" that line in the old config: `delete firewall name LAN-to-DMZ rule 10 destination address 172.16.150.2` and replaced it with the proper set: `set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.3` then commit and save
> After this little fix the connection from wks and web01 worked fine
>
> ![image](https://github.com/user-attachments/assets/9289031a-bc8d-46a1-9899-16c5f7552947)

Then I made a rule for mgmt01 and port 22, using source instead of destination

![image](https://github.com/user-attachments/assets/b4ab9422-5954-4593-ae3a-fc708a2ae26e)

> I actually had to change this later to specify the source as the address, and the destination with just the port, since ports don't work with source
>
> ![image](https://github.com/user-attachments/assets/9f87bf3e-da53-40aa-b471-c08cd70fb85a)

## WAN/LAN Connections

For this section I set it up similar to the DMZ with the following config:

![image](https://github.com/user-attachments/assets/bd65a758-e1f4-4630-97b6-29139f9105ab)

Allow established connections to continue:

![image](https://github.com/user-attachments/assets/19796a52-9e18-4f22-b6cb-cbd65a286a71)

Then associated those policies with their appropriate zones

![image](https://github.com/user-attachments/assets/2cae46fd-52e6-44e4-a1e2-2e358d09dd56)

# Firewall MGMT

Create LAN and MGMT Zones
 - Eth0 - LAN
 - Eth1 - MGMT

**Always set the zones up first**

![image](https://github.com/user-attachments/assets/11ba7c2b-1cdd-4ba6-9876-198455f377c2)

Create the firewalls with default-action drop and enable-default-log

![image](https://github.com/user-attachments/assets/f001c77e-fb4f-499a-b7b9-bb149d9de023)

Assign the firewalls to the zones

![image](https://github.com/user-attachments/assets/9bb90e81-4e4b-4419-bd84-be8fb1fed57c)

## LAN-to-MGMT

Requirements:
 - Allows 1514,1515/tcp from LAN to wazuh
 - Allows 443/tcp from mgmt01 on LAN to wazuh
 - Allows 22/tcp from mgmt01 on LAN to wazuh
 - Allows established traffic back through the related firewall

I started with rule 1 to allow established connections through

![image](https://github.com/user-attachments/assets/2261fcfd-f9d3-411e-852d-8adf98d00ddb)

Then did the wazuh rule (10), similar to on fw01

![image](https://github.com/user-attachments/assets/ef3ff3c6-9de7-44f9-b2d8-be8e73951b56)

Next was 443/tcp from mgmt01 on LAN to wazuh

<img width="555" alt="Screenshot 2025-02-19 at 11 57 47 AM" src="https://github.com/user-attachments/assets/49efd577-4915-42c3-b1f5-50b4156a20ce" />

 - Like the previous specific port one, I needed to declare the port on the destination and not the source, only the source address can go in the source section

Next the ssh rule with port 22

<img width="389" alt="Screenshot 2025-02-19 at 1 06 09 PM" src="https://github.com/user-attachments/assets/4b64a53f-5a9a-4978-8d20-f5f524c5a7b1" />

## MGMT-to-LAN/DMZ

Requirements:
 - Allows MGMT to initiate any connection to the LAN
 - Allows MGMT to initiate any connection to the DMZ
 - Allows established traffic back again

Again, I started with rule 1 to allow established traffic back again, same as the last ruleset

<img width="552" alt="Screenshot 2025-02-19 at 1 09 04 PM" src="https://github.com/user-attachments/assets/1abc6e1f-c38d-4cba-8b8d-ae7e44d3e5dd" />

Then rule 10 to allow any connection to the LAN

![image](https://github.com/user-attachments/assets/d03e3877-330c-4a2f-a3a9-6376e0b2f113)

And finally, I recreated something similar for the MGMT-to-DMZ rule on the MGMT-to-LAN firewall:

<img width="952" alt="Screenshot 2025-02-24 at 1 46 57 PM" src="https://github.com/user-attachments/assets/26584cd8-f5eb-4c17-9c7c-523490accd94" />

## Debugging

I think that once I had reverse-engineered how the configurations can translate to commands, editing the configs were very easy. For debugging, I did a ton of comparison with what I knew worked, and looked at logs (since we enabled logging on all the firewalls). For the most part, I didn't have a ton of issues, and when I did I was able to ask for and get help rather easily.