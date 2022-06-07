The specified host network collides with a non-hostonly network!
This will cause your specified IP to be inaccessible. Please change
the IP or name of your host only network so that it no longer matches that of
a bridged or non-hostonly network.

Bridged Network Address: '0.0.0.0'
Host-only Network 'enp2s0': '0.0.0.0'


### Solution

Run the below command to install the vagrant plugin.

`vagrant plugin install vagrant-auto_network`