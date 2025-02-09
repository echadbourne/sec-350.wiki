Install wazuh:
 - `curl -sO https://packages.wazuh.com/4.7/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i`

*Make sure to screenshot or somehow save the long password provided at the end*

Once the installation is complete, access the dashboard at https://172.16.200.10:443 and log in with the password provided

![image](https://github.com/user-attachments/assets/dac50033-ed45-48fc-a881-6e10b40cac8f)

Find the groups, Dropdown next to logo > Management > Groups
 - Make a new one called "linux"

![image](https://github.com/user-attachments/assets/9d77cf06-bcee-480b-b823-09a46115783d)

Then go to the agents section, and select the right settings to create a command to run on the computer of choice, in this case web01, to install an agent. This is what I did for mine:
 - Linux - RPM64 (I hope this was right)
 - Server address - 172.16.200.10
 - Group - Linux

This gives you a command to run to install the agent, which looks like this:

![image](https://github.com/user-attachments/assets/743bf557-cc27-4c74-b1f2-2d103250d19e)

Then you start the agent with these commands:
 - `sudo systemctl daemon-reload`
 - `sudo systemctl enable wazuh-agent`
 - `sudo systemctl start wazuh-agent`
