How to Deny access to root on ssh server:
~ On ad01 edit sshd_config file with sudo vi /etc/ssh/sshd_config
~ Scroll down till you get to where it says # Authentication:
~ Under that change PermitRootLogin yes to PermitRootLogin no
~ next press esc
~ Enter :x 
~ Type sudo systemctl restart sshd
Once you have done this you should no longer be able to login as root.