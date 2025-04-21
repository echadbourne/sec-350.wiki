## Domain Services

Start by installing active directory services on MGMT02 (Make sure to take a snapshot beforehand)

Open Server Manager, Manage > Add Roles and Features
 - Active Directory Domain Services

The server then needed to be promoted to a domain server, so I did so, adding a new forest and naming the domain `elizabeth.local`

Then I hit install to promote MGMT02 to a domain controller, and waited