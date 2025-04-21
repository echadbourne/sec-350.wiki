## Domain Services

Start by installing active directory services on MGMT02 (Make sure to take a snapshot beforehand)

Open Server Manager, Manage > Add Roles and Features
 - Active Directory Domain Services

The server then needed to be promoted to a domain server, so I did so, adding a new forest and naming the domain `elizabeth.local`

Then I hit install to promote MGMT02 to a domain controller, and waited

### WKS01 Domain Connection

https://learn.microsoft.com/en-us/answers/questions/901610/tcp-and-ud-ports-required-for-communication-betwee

Based on this research, it seems that the ports I need to allow for communication are as follows:

UDP
 - 88
 - 135
 - 138 - file replication service
 - 389
 - 445
 - 464
 - 53
 - 1025 - 5000
 - 49152 - 65535

TCP
 - 135
 - 139 - file replication service
 - 445
 - 464
 - 3268 and 3269
 - 53
 - 1025 - 5000
 - 49152 - 65535

