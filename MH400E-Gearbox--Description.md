## MH400E Gearbox:
There are eighteen speeds, set through a three speed input shifter, a three speed mid shifter and a two speed back gear.

[This video is of a Deckel FP gearbox, but the mechanic arrangment is similar to the MAHO.](https://www.youtube.com/watch?time_continue=1&v=hNaENArN_JA)

[Here is a video demonstrating the gearchange from 80 to 4000rpm](https://youtu.be/zk7aIwUx-aI)

[And a second video showing it stepping through all the gear ratios.](https://youtu.be/FnpPUbspe24)

![The gear shifters](https://forum.linuxcnc.org/media/kunena/attachments/2917/P9090003.JPG)
MAHO color coded the gear positions. 
- On the Input and Mid stages, the mid position  is blue. The fully clockwise position, which MAHO called left hand, is red, while the fully counterclockwise or RH  position is yellow.
- On the Reducer/backgear stage, the CW or LH position is grey, while the counter clockwise or RH position is green. There is also a neutral position, which is marked in blue. 
This color scheme is also used to make the feedback switch logic chart below more legible.

![Gear schematic](https://forum.linuxcnc.org/media/kunena/attachments/2917/MAHO400ESpindlespeeds.gif)
The gearbox has three shifters, each powered by a 24VDC  motor.
![Shifter schematic](https://forum.linuxcnc.org/media/kunena/attachments/2917/MAHO400EGearboxshifterpower.gif)
A total of 8 relays are involved in actuating the shifter motors, 
![Realy Schematic](https://forum.linuxcnc.org/media/kunena/attachments/2917/MAHO400EGearboxrelays.gif)
...with feedback to the controller through 15 micro switches activated by cams. 
![The feedback cams](https://forum.linuxcnc.org/media/kunena/attachments/2917/P9090004.JPG)
![Feedback logic diagram](https://forum.linuxcnc.org/media/kunena/attachments/2917/Gearboxcontrolchangepositions.gif)
![Feeedback schematic](https://forum.linuxcnc.org/media/kunena/attachments/2917/MAHO400EGearboxfeedbackswitches.gif)
The mechanical and electrical function of all three shifters is the same. During gear change, the main spindle motor is twitched back and forth. The actuation of the shifters has to be done sequentially, otherwise if one stage is between gears, then for the other stages the twitching will not assist meshing the gears .  Links (LH), Rechts (RH) , Mitte (Mid),  Links vorabschaltung (LH Premature stop) and Links-Mitte (LH-MID)  are the five cams of on transmission stage . 
Links-Mitte (LH-MID)  is to tell the controller whether to go right or left to get to the middle gear. This is the switch which if you start in wrong direction the motor does not have enough power to lock the gear in. It is important for the timing that the gear motor starts with the right direction from the main spindle turning. 

Note: Links vorabschaltung (LH Premature stop) is to slow down the motor when close to the middle gear so that is does not overshoot. It only works if the relay 11k3 is enabled, so if we want to go to the middle gear we must enable the 11k3 to slow down the motor right before reaching the middle. This LH Premature stop switch is not input into the LinuxCNC controller, it operates in the electrical circuit to switch the applicable motors variable resister into the circuit. Each motors resister is mounted at the top of the 28A1 relay board. 

![The relay board 28A1 in the door of the MAHO control cabinet](https://forum.linuxcnc.org/media/kunena/attachments/2917/PB140064.JPG)

The interface between the MAHO 28A1 relay board and LinuxCNC is through a MESA 7i84 card. All of the gearbox control interface is on the connector row TB3, except the E-Stop and Machine-is-on signals which were implemented on TB2.

![Connection of MAHO 28A1 to Mesa 7i84](https://forum.linuxcnc.org/media/kunena/attachments/2917/PB140063.JPG)

The signal path is as follows:
![MAHO MH400 E Gearbox control signal path table](https://forum.linuxcnc.org/media/kunena/attachments/2917/7i84_TB3_Pin_allocation_rev_02.GIF)


## The existing Phillips 432 implementation
The Phillips 432 NC controller was built with various processors, the cheapest and weakest of which was an Intel 8088. This is what powered mine. As such the Phillips 432 would fault out if the G Code file included a spindle speed which was not supported. Give the vastly improved processing power of any machine running LinuxCNC, this limitation is not necessary.

In this comp, all speeds below 80rpm (except zero, see below) will be interpreted as 80rpm. All speed between 80 and 4000 will be mapped to the nearest available gearbox speed, and any speed >4000 will be set as 4000rpm.

In the Phillips 432 if the spindle speed = 0 was commanded, the control would set the gearbox into neutral. This is a useful safety feature if static tooling such as a touch probe is fitted in the spindle, and will be retained in this comp. 

## LinuxCNC Integration
This component is called through the [machine].hal entries as follows, and will be run with the Servo thread (1kHz in my implementation).

`loadrt mh400e_gearbox`

`addf mh400e-gearbox servo-thread`

Note: hyphens can not be used in file names, but the halcompiler converts underscores to hyphens, hence the different syntax in the two lines of the .hal file.

## E-STOP
If the gearbox.comp encounters a situation which it can not deal with, it will trigger an E-STOP, and deenergise all the gearbox output relays. Since the 24VDC bus (rail 200) which powers the gearbox control system is de-energised in the case of an E-Stop, this software de-energising of the relays is an additional safety measure.

## OUTPUT0 - MOTOR_MID_POS 
This signal energizes the 11K3 "Select mid position" relay. It is controlled by LinuxCNC. It has three sets of contacts, one for each gear stage motor.

![Wiring Relay 11k3](https://forum.linuxcnc.org/media/kunena/attachments/2917/Motorrelayselectmidposition.GIF)

This relay needs to be energized if the gear shaft move is aiming for a middle position. 
When you go to a middle position you need to lower the motor speed so it does not overshoot, because it may keep rotating a bit by inertia after being disabled at full speed. This does not seem to be a problem at the "end points", where we assume it reaches mechanical hard-stops which also prevent it from turning further after it is denergized. The motor speed is reduced by inserting a resister in series with the motor. 

![Schematic of gear change motor](https://forum.linuxcnc.org/media/kunena/attachments/2917/Motorrelayselectmidposition2.GIF)

11K3 is normally closed, so the motor speed reduction variable resister 11R3 is normally bypassed, resulting in full motor speed. For the motor to slow down, 11K3 needs to be energized by LinuxCNC. The speed reduction cam's switch 11S14 provides a parallel bypass path. For current to flow throw the resister, and thus reduce motor speed, both the relay 11k3 has to be energized, as well as the cam  must open switch 11S14.

While the deceleration would work mechanically with just the CAM switch, MAHO added the parallel path through relay 11K3 so that a move from LH to RH doesn't have to slow down as it passes the middle position.

## OUTPUT 1 - BACK GEAR  MOTOR
This output controls the 11K4 relay, which positions the back gear (also know as the reducer or the output stage).

## OUTPUT 2 - MID STAGE  MOTOR
This output controls the 11K5 relay, which positions the middle stage.

## OUTPUT 3 - INPUT STAGE  MOTOR
This output controls the 11K6 relay, which positions the input stage.

## OUTPUT4 - REVERSE DIRECTION
At the lowest speed (80rpm) the gear shafts are each in the lowest gear ratios:
...the input and mid shafts are at the position Blue = Input_Center = 0010, while the reducer or output shaft is in the position Grey = Input_LH + Input_LH_Center = 1001.

When the gear box moves from 80rpm to 100RPM, it only needs to move the input shaft, from BLUE (0010) to the RED= Input_LH + Input_LH_Center= 1001 position. We are defining this as a clockwise (CW) move, as that is what the physical shaft rotation is:
![Use of Output 4](https://forum.linuxcnc.org/media/kunena/attachments/2917/Output4logic.jpg)
Note: in case this assumption is backwards, please comment this clockwise/ counterclockwise (CW/CCW) well in the code, so it will be easy to reverse if the assumption is wrong. 

For the move from 100 to 125 rpm, again only the input shaft is involved. We move from RED= Input_LH + Input_LH_Center= 1001, to YELLOW = Input_RH = 0100, so the direction of rotation will need to be reversed, to go back past blue to yellow.So for this move, we need to energize OUTPUT4 = REVERSE_DIR before energizing OUTPUT3.

Any combination of starting gearbox ratio and commanded ratio needs to be possible, so the COMP needs to be able to work out from any starting position, which shaft needs to turn in which direction to achieve the commanded speed.

In the case that both Reverse direction and gear shaft motor relays are energised at the same time, but the motor relay closes first, folowed by the reverse relay switching with the EMF already rising, arcing of the relays contacts could occur. To prevent this, a delay of 100ms will be implemented whenever the reverse direction Output4 is energised or deenergised, before energising a gear shift relay (Outputs 1-3).

## Output 5 - Gear change start
Output 5 controls the relay 11K8. This pin needs to be energised at the start of a gear change sequence, and deactivated once the target gear ratio has been achieved.

## Outputs 6 and 7 - Twitching
During gear change, the main spindle motor is twitched back and forth. The actuation of the shifters has to be done sequentially, otherwise if one stage is between gears, then for the other stages the twitching will not assist meshing the gears. The  twitching is executed through Output 6 turning the main spindle motor slowly CW, and Output 7 slowly CCW. The timing for the twitching relays is as follows:
[pin Output6, wait 800ms (800 threads) , pin Output6 off, wait 200 ms ( threads), pin Output7, wait 800 ms (threads), pin Output7, wait 200ms ( threads)]

## Spindle stopped inputs
The MAHO provides a separate hardware feedback to the control. Spindle_stopped is the hardware signal controlled by relays. It is input to LinuxCNC on the MESA 7i84 at pin TB2-4 (Input 19) in my implementation. This input to LinuxCNC and thus to the gearbox.comp is used as an inhibit, to prevent gear change if the spindle is already turning.

## Spindle_at_speed
LinuxCNC has the standard pin motion.spindle−at−speed IN BIT. 
Motion will pause until this pin is TRUE, under the following conditions: 
- before the first feed move after each spindle start or speed change; 
- before the start of every chain of spindle-synchronized moves;
-and if in CSS mode, at every rapid->feed transition. 
Once gearbox.comp has completed the commanded speed change, it will signal this back to LinuxCNC by setting the motion.spindle−at−speed pin TRUE.


