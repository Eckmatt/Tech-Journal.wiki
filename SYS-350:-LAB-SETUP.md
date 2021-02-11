#SYS-350 Lab Setup

You're eyes aren't deceiving you. It's really happening. This is gonna take a while. Let's get into it.<br>

###Part 1: Configuring ESXi

First things first, I needed to install ESXi onto my server. Since I was accessing the server virtually, I needed to configure a virtual CDROM and boot from that, which proved fairly easy - IPMI makes this fairly simple, although I did have to mess around with the UI before I got the grip of it. After that, ESXi started installing and it configured itself without problems. Once that was done, I had to go into the ESXi web client and activate the VMware license. Under the "manage" tab in the web client, there was a licensing tab where I was able to plug my license in no problem. After that, I created a port group and vSwitch for my network, and set to configuring my VYOS firewall.

###Part 2: Configuring VYOS

I used these steps to configure VYOS, made by somebody more knowledgeable than me [here](https://github.com/VirTaylor/champlain-sys350-public/wiki/Gateway-Provisioning). I even configured DHCP on VYOS, which made networking a little easier.

###Part 3: AD
We weren't using the AD machine for much here, in order to complete the Lab, I simply created the new machine, installed the Windows Server Core to it, and then used "sconfig" to network it, making sure it was ping the firewall, etc.

###Part 4: MGMT
Creating management was simple really - I installed the OS to a new machine via the ISO, and I set about networking it when it was done, which was very easy, because having DHCP set up meant it was already networked and able to access the internet without me having to do the extra work. I decided to keep DHCP, because 10.0.17.100 is technically in the range of my DHCP lease, so I set this box to DHCP to avoid future conflicts with that.

###Part 5: Nested ESXI
This was the part that actually proved difficult. In order to set up nested ESXI, I followed the instructions provided by my actual esxi server to create the new box. I decided to give each of them about 10 GB of RAM, although I wouldn't be surprised if I will need more. I struggled for a while in setting them up - you have to provide the machine with a root password as your making it in ESXI, even though ESXI doesn't tell you to give it one. Also, by default it configures the machines with two network cards both plugged into the same LAN, which was causing issues with trying to reach the box. However, once I sorted out all those issues, the box was useable and could be accessed via the web client on management.