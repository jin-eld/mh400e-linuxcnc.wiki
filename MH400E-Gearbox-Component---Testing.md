## Introduction
This lists the activities to test this component. The prerequsite here is having a Linuxcnc set up installed from the liveCD. This is based on debian wheezy / LinuxCNC 2.7.14.

## Running the simulator

Copy the entire set of files from github into a folder such as /home/linuxcnc/gearbox_sim

cd .. up to you linuxCNC folder

`sudo halcompile --install mh400e_gearbox.comp`

`sudo halcompile --install mh400e_gearbox_sim.comp`

In a different terminal as normal user you can start it with. You will be using this command a lot.

`halrun -f mh400e_gearbox_sim.hal`

## Testing the feedback from the gearbox.
To test the feedback, we need to connect with the hardware. Since my gearbox interface is on a mesa 7i84, the following is added to the mh400e_gearbox_sim.hal

`loadrt hostmot2`

`loadrt hm2_pci config=" num_encoders=3 num_pwmgens=0 num_stepgens=0 sserial_port_0=300xxx" `

the next two lines have to be after `loadrt threads name1=mh400e-sim-thread period1=1000000` in the hal file.

`addf hm2_5i25.0.read          mh400e-sim-thread`

`addf hm2_5i25.0.write         mh400e-sim-thread`

The gearbox interface hardware only works with the machine released from E-Stop, so this was also added.
# --- MACHINE STATE --- 
#Output MACHINE-IS-ON to latch the 19K1 relay.

`net machine-is-on => hm2_5i25.0.7i84.0.2.output-08`

`sets machine-is-on true`

Once you start the simulator with `halrun -f mh400e_gearbox_sim.hal`, yuo should hear the 19K1 relay close. when you push you physical start button (SH1) "Hydraulic Start" from MAHO, the machine should release from E-Stop and latch on.

On my user interface module I made for my machine, the touchscreen used only has 1024x768 resoution. To be able to see the feedback pins, in the maho_gearbox.xml file I had to comment out  all the control stuff:

in the line above, 

`<labelframe text="Speed Settings">`
add: 

`<!--`

and after `<labelframe text="Gearbox Control Pins">`
add:

`-->`

This meant that net lines which include signals created by those parts of the XML also have to be commented out of the mh400e_gearbox_sim.hal file. search for the following and comment out their lines.

`sim-apply-speed`

`sim-stop-spindle`

`sim-slow-motion-mode`

`sim-trigger-estop`

At this point, when you run the simulator, and release E-stop on the machine, the gui should display the gearbox feedback pin states, and the display the spindle speed, as you manually rotate the gear shifters with an allen key.