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

I `ssh`-ed to rw01 from mgmt01, `cat`-ed the public key on rw01, and then `ssh`-ed to jump from mgmt01. I `ssh`-ed to my named sudo user, switched to the passwordless user, created the `.ssh` folder by `ssh`-ing to a random host, and added the `authorized_keys` file with the contents of rw01's public key (copied from the other terminal that is connected to rw01)
