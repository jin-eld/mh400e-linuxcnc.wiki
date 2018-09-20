## Introduction
This lists the activities to test this component. The prerequsite here is having a Linuxcnc set up, in this case it was debian wheezy / LinuxCNC 2.7.14.

## Running the simulator

Copy the entire set of files from github into a folder such as /home/linuxcnc/gearbox_sim

cd .. up to you linuxCNC folder

`sudo halcompile --install mh400e_gearbox.comp`

`sudo halcompile --install mh400e_gearbox_sim.comp`

In a different terminal as normal user, in that sim folder,  you can start it with the following command. 

`halrun -f mh400e_gearbox_sim.hal`
You will be using this command a lot.

If you shut down your system, when you restart it, you will need to run the following in the /linuxcnc directory before starting the sim again.

`source scripts/rip-environment`

## Testing the feedback from the gearbox.
To test the feedback, we need to connect with the hardware. Since my gearbox interface is on a mesa 7i84, the following is added to the mh400e_gearbox_sim.hal

`loadrt hostmot2`

`loadrt hm2_pci config=" num_encoders=3 num_pwmgens=0 num_stepgens=0 sserial_port_0=300xxx" `

the next two lines have to be after `loadrt threads name1=mh400e-sim-thread period1=1000000` in the hal file.

`addf hm2_5i25.0.read          mh400e-sim-thread`

`addf hm2_5i25.0.write         mh400e-sim-thread`

The gearbox interface hardware only works with the machine released from E-Stop, so this was also added.

`# --- MACHINE STATE --- `

`#Output MACHINE-IS-ON to latch the 19K1 relay.`

`net machine-is-on => hm2_5i25.0.7i84.0.2.output-08`

`sets machine-is-on true`

Once you start the simulator with `halrun -f mh400e_gearbox_sim.hal`, you should hear the 19K1 relay close. When you push your physical start button (SH1) "Hydraulic Start" or whatever you replaced this with, the machine should release from E-Stop and latch on.

On the user interface module I made for my machine, the touchscreen only has 1024x768 resolution. To be able to see the feedback pins, in the maho_gearbox.xml file I had to comment out  all the control stuff as follows:

in the line above, `<labelframe text="Speed Settings">`
add: 

`<!--`

and after `<labelframe text="Gearbox Control Pins">`
add:

`-->`

This meant that nets which include signals created by those parts of the XML also have to be commented out of the mh400e_gearbox_sim.hal file. Search for the following and comment out their lines.

`sim-apply-speed`

`sim-stop-spindle`

`sim-slow-motion-mode`

`sim-trigger-estop`

At this point, when you run the simulator, and release E-stop on the machine, the gui should display the gearbox feedback pin states, and the display the spindle speed, as you manually rotate the gear shifters with an allen key.

## Testing the twitching of the main spindle.
To test this, you need to add the mesa output pins to the nets of the CW and CCW signals. for this the following changes are made to the mh400e_gearbox_sim.hal  file.

`net activate-spindle-twitch-cw mh400e-gearbox.twitch-cw => mh400e_sim_gui.spindle-twitch-cw-in  hm2_5i25.0.7i84.0.0.output-06`

`net activate-spindle-twitch-ccw mh400e-gearbox.twitch-ccw => mh400e_sim_gui.spindle-twitch-ccw-in hm2_5i25.0.7i84.0.0.output-07`

Twitching will be started when the comp receives a speed different from the current gearbox speed. To test this, we comment out the line:

`net link-target-speed mh400e-gearbox-sim.spindle-speed-out-abs => mh400e-gearbox.spindle-speed-in-abs`

Now, once the simulator is running, open a second terminal window and command a different speed with:

`halcmd setp mh400e-gearbox.spindle-speed-in-abs 400` The number can be any speed different to the current reported speed.

Now the twitching relays 11K9 and 11K10 should be alternately energised, so you will hear them clicking.Once that is working, add  `hm2_5i25.0.7i84.0.2.output-05`to the end of the following:

`net set-gear-shift-start mh400e-gearbox.start-gear-shift => mh400e_sim_gui.start-gear-shift mh400e-gearbox-sim.start-gear-shift`

Once the 11K8 relay is energised, the spindle should alternately rotate slowly CW/CCW for about a second each way.
[Here is a video of the result.](https://youtu.be/-c_rgx7LH3k)

## Testing the gear changes
For the next step, you need to add the gearbox control relay pins to the net in the HAL.Initially the gearbox shifters were each set to their mid (blue) positions, except the back gear was set to silver (low gear). That is 80rpm. To check whether the rotational sense was correct, the speed command `halcmd setp mh400e-gearbox.spindle-speed-in-abs 100` was given, which should move the input shaft CW to the red position. On our first attempt this was backwards, so the direction in the comp had to be reversed, and recompiled.

After that, the system followed speed commands perfectly.
[Video of the LinuxCNC gearbox.comp changing gears](https://youtu.be/2gnshhzU7eI)
