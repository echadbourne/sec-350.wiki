Delete static configurations with: `ip route delete [destination] via [next gateway]`

Set the following on fw01

![image](https://github.com/user-attachments/assets/44245166-59fd-46a1-b81c-de41fbb3cb05)

I then decided to use log01 as my jump box, and logged into it to turn of rsyslog

## SSH Weirdness

Start by creating a new passwordless user called [name]-jump
 - `adduser [name]`

Then make a key, I did this similar to how I generated keys for log01 before

`ssh-keygen -t rsa` - generate a key
 - Make sure to name it something different, I named mine "jumpkey"

Copy the public key to jump:

**This section is not finished as this won't work since it is outside the network**

`ssh-copy-id -i jumpkey.pub echadbourne-jump@172.16.50.4`
