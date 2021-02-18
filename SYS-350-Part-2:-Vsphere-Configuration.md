### Intro
For this lab, I set about configuring Vsphere to run on my network, so I could use that to manage my nested ESXI servers. In this documentation, I will be detailing my notes on this process as well as problems I ran into along the way.

### Part 1: Install
Installing Vsphere is a multifaceted process, but the installer does a pretty serviceable job of guiding you through it. I did initially get confused, thinking that I should mount the VCSA to my nested ESXI device rather than mount it to the physical host. In order to install the VCSA, you must first provide the installer with the ESXi machine's ip or hostname, username, and password. Using the root username and password here is probably the easiest. Once that is done, you have to give the new VCSA a name, as well as a root password. Then, select the deployment size, I chose to deploy mine as small, which is ultimately based on how many hosts and machines you wanted to configure. Once you've done that, assign the final pieces of information, mainly the FQDN, and wait for the Appliance to configure itself. This usually takes a couple minutes. 

### Part 2: Configure
Once you've completed step 1, return to the installer or access the web client to configure part 2 of the VCSA install process. For this process, provide the machine with some credentials, and finalize the config you established in part 1, because once part 2 finishes, it becomes difficult to change a lot of those configs. Then, if everything was completed without any problems, the VCSA client should be accessible via the web client at the address you gave it in part 1.


### Part 3: vCenter
Log into vCenter using the credentials you gave it in part 1. First, select the menu, and go to administration. Go to "Users and Groups", create a named user, then go to "Groups" and add that user to the Administrator group. Once this is done, make a new cluster on your device, configure a datacenter, then add your ESXi hosts via their host name or their IP address by clicking "Add host".