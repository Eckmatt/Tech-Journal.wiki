# CENTOS 8 LAB

After being presented with the centos8 machine, i set about configuring with the defaults for my network, a new static ip address (10.0.5.123 using nmtui), and usual GW and DNS servers (10.0.5.2 and 10.0.5.5 respectively). Once I had done this, i went into the sshd config file and disabled ssh root login, and established a ssh session from my mgmt machine. 

Once I did this, was instructed to set up new network configurations using nmcli, which prompted me to consult the web for easy ways to go about this. NMCLI, as one might expect (I would imagine the "cli" stands for "command line interface") and figured out that it functions similar to firewall command lines I've worked with before. I figured out I could use "dev status" to show all of my interfaces, their connection status, as well as their name. And I could use "show " plus the name of one interface to display its configuration. Then, I figured out how to use mod, and found that I could "mod ens192 ipv4.address 10.0.5.234/24" to give the ens192 device the manual ip address I wanted.


Once this was done, I set about adding my centos8 machine to my domain. Since my DNS was already configured to my AD machine, I found a short guide online that told me to install some prereqs: realmd, sssd, oddjob, oddjob-mkhomedir, adcli, samba-common-tools, and krb5-workstation. Once I installed these, I used realm to discover and join my domain (matt.local). Once I did this, I found I could login to my domain administrator account on my centos8 machine, which I used the local admin on said machine to give my domain administrator root privileges on centos8. Once I had finished setting this up, I installed cockpit-dashboard (as it didn't come pre-installed) and I installed cockpit onto web01 and added it to my cockpit dashboard, allowing me to configure it from the cockpit web client. 

## Things that helped me in this Lab:
https://ostechnix.com/cockpit-monitor-administer-linux-servers-via-web-browser/#:~:text=Click%20on%20the%20"Dashboard"%20button,to%20monitor%20and%20click%20Add.
https://www.server-world.info/en/note?os=CentOS_8&p=realmd