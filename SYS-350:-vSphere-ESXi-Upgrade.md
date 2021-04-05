## vSphere/ESXi Upgrade

### Day 1: 4/4/2021
1. Go to the Appliance Management of vSphere by accessing vSphere client on port 5480 (for example, http://10.x.x.x:5480)
2. Login using your admin credentials and go to the "update" tab
3. Select the appropriate update you wish to install from the menu, then click "stage and install"
4. Wait for the update to finish installing, and you should be good to go once its done


### Day 2: 4/5/2021
1. Day 2 means we're going to update our nested esxi boxes
2. In vSphere, go to the "menu" and select "update manager"
3. Click "Baselines" and select "New" and then, "Baseline"
4. Configure your baseline with the appropriate settings (for example, I gave mine all of the critical esxi 6.7 patches)
5. Go to each ESXI box in hosts and clusters, and select "updates" then "attach" your new baseline at the bottom of the update page
6. Put the ESXI hosts into maintenance mode, then select the baseline in the "Update" page, and then click "remediate". This will take a while.
7. Once you've remediated all the hosts, use the "check compliance" button to make sure all of the proper updates were installed.