# Getting an account
To get a Discovery account, follow the steps described [here](https://rc.northeastern.edu/getting-access/). They'll email your PI/some other sponsor to double-check that they approve of you using the cluster. Make sure you let your PI/other sponsor know that you are requesting an account so the email doesn't get lost in the shuffle! 

# Becoming a member of the `netsi` group
To become part of the `netsi` user group and gain access to the `/work/netsi` directory and priority `netsi` computing partitions, you'll need to email `rchelp@northeastern.edu`. They will ask the NetSI person who gatekeeps access to approve/deny your access (as of April 2025 this is Matteo) and then get you set up.

# Setting up your workspace
You can make a directory in `/work/netsi/` with your username to store your projects. You will also have a home directory (`/home/USERNAME`) but this has limited storage space relative to the `/work/netsi` directory. Be aware of the [inode quota](https://www.computernetworkingnotes.com/linux-tutorials/disk-quota-terminology-explained.html) -- this refers to the maximum number of files a user or group can have in a particular directory -- and total disk space allotted to NetSI folks. If (for example) you're making a bunch of virtual environments with tons of packages or unpacking highly nested repositories, you may run up against the inode quota. This is not ideal because this will ruin jobs for everyone in the `netsi` group using that space (including folks in London or at the Roux Institute). 

For some very useful and comprehensive explanations of some of Discovery's features, check out [Minami Ueda's website](https://minamiueda.com/docs/computation/hpc/intro/discovery). 

# Basic Usage Pointers
You can access Discovery in your browser using the [Open On Demand interface](https://ood.discovery.neu.edu). This is useful for browsing files and accessing various applications, including Jupyter Lab. You can also access a Discovery terminal via the `Clusters` tab at the top of the screen. 

You can also set up SSH keys and do the passwordless SSH access thing with your computer's terminal. Here are instructions for [Mac](https://rc-docs.northeastern.edu/en/latest/connectingtocluster/mac.html), [Windows](https://rc-docs.northeastern.edu/en/latest/connectingtocluster/windows.html), and [Linux](https://rc-docs.northeastern.edu/en/latest/connectingtocluster/linux.html). 

The documentation for Discovery is generally useful and lives [here](https://rc-docs.northeastern.edu/en/latest/index.html). 