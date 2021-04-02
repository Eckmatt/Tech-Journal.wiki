## vMotion Lab
The purpose of this lab was to set up a basic setup for vMotion, and make sure that it is working within my nested esxi cluster.

### Day 1: 3/31/21
1. Created a new "TEST01" VM on esxi1, per lab specifications
2. Turned the VM on, then right clicked it and selected "Migrate"
3. Selected the third option "Change both compute resource and storage"
4. Selected esxi2 to migrate to
5. Chose default settings for the rest of the wizard
6. First thing that ran was "relocate virtual machine" in recent tasks. This failed.
7. Going back over the lab, I realized that I had not yet configured a cluster, so I set about clustering my 3 nested esxi boxes, and then configured DRS and set it to "Fully Automated"
8. 