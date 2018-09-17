## Introduction
This lists the activities to test this component. The prerequsite here is having a Linuxcnc set up installed from the liveCD. This is based on debian wheezy / LinuxCNC 2.7.14.

## Running the simulator

Copy the entire set of files from github into a folder such as /home/linuxcnc/gearbox_sim

cd .. up to you linuxCNC folder
sudo halcompile --install mh400e_gearbox.comp
sudo halcompile --install mh400e_gearbox_sim.comp

In a different terminal as normal user
halrun -f mh400e_gearbox_sim.hal

## Testing the feedback from the gearbox.




