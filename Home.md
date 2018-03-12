# Installation Guide


1. Login to your Server, change in your User Home or root Directory
2. Download the SSH-Banner Script for Linux with `sudo wget https://github.com/HydrexHD/SSH-Banner-Linux/archive/master.zip`.
3. unzip master.zip with `sudo unzip master.zip` if you don't have install unzip use `sudo apt install uzip`.
4. Change in Directory `cd SSH-Banner-Linux-master`
5. Save your `/etc/update-motd.d` Directory with `sudo mv /etc/update-motd.d /etc/update-motd.d-back`
6. Copy the Folder `SSH-Banner` and `update-motd.d` in the Directory `/etc` with `sudo cp -R SSH-Banner-Linux-master/update-motd.d/ /etc/ && sudo cp -R SSH-Banner-Linux-master/SSH-Banner/ /etc/`
7. Copy the `Bootcount` file in `SSH-Banner-Linux-master/init.d` to `/etc/init.d/` with `cd SSH-Banner-Linux-master/init.d && sudo cp Bootcount /etc/init.d/` 