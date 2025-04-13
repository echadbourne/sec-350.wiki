To start with I needed to do some magic with ssh to make the key work for both Putty and ssh via powershell, to do this I generated a key with `ssh-keygen` and added the public key to the list of keys in jump for the `echadbourne-jump` user. Then I needed to edit the permissions of my new key so that I was the owner and there were no other groups on it

<img width="762" alt="Screenshot 2025-04-13 at 11 49 34 AM" src="https://github.com/user-attachments/assets/3d985184-6915-429c-a338-74bd50740a4e" />

and then I was able to ssh to jump via powershell AND Putty
 - `ssh -i .ssh\id_rsa echadbourne-jump@10.0.17.131`

In progress command (does not work)
- `ssh -p 22 -L 9999:172.16.200.11:3389 echadbourne-jump@10.0.17.131 -i .ssh\id_rsa`

OR Putty Method

<img width="452" alt="Screenshot 2025-04-13 at 12 20 37 PM" src="https://github.com/user-attachments/assets/6f2199ae-d074-43b8-8c4c-4ff50afc3be3" />

Edit /etc/ssh/sshd_config

GatewayPorts yes

