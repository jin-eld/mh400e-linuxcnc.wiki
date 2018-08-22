# MAHO MH400E LINUXCNC Gearbox Control Component Specification

## Introduction:
The aim of this component is to implement a LinuxCNC component to control the 18 speed gearbox of a 1986 MAHO MH400E CNC machine.

## The existing Phillips 432 implementation
The Phillips 432 NC controller was built with various processors, the cheapest and weakest of which was an Intel 8088. This is what powered mine. As such the Phillips 432 would fault out if the G Code file included a spindle speed which was not supported. Give the vastly improved processing power of any machine running LinuxCNC, this limitation is not necessary. 
[***Open request to confirm this***](https://forum.linuxcnc.org/12-milling/33035-retrofitting-a-1986-maho-mh400e?start=440#116416)

_In this comp, all speeds below 80rpm (except zero, see below) will be interpreted as 80rpm. All speed between 80 and 4000 will be mapped to the nearest available gearbox speed, and any speed >4000 will be set as 4000rpm._

If spindle speed 0 was commanded, the control would set the gearbox into neutral. This is a useful safety feature if static tooling such as a touch probe is fitted in the spindle, and will be retained in this comp. 

## LINUXCNC Integration
This component is called through the machine.HAL entry, and will be run with the Servo thread (1kHz in my implementation).

## OUTPUT4 - REVERSE DIRECTION
Q:Can I always assume that in relation to where I am now, going into a higher gear is always CW and going into a lower gear is always CCW?

A: 
Short answer: No.

Long answer:
Lets look at the progress through the first four gearbox speeds. At the lowest speed (80rpm) the gear shafts are each in the lowest gear ratios:
![Explanation when the gearbox needs the reverse direction pin enabled.](https://forum.linuxcnc.org/media/kunena/attachments/2917/ExplainCWvrsCCW.gif)

...the input and mid shafts are at the poistion Blue = Input_Center = 0010, while the reducer or output shaft is in the position Grey = Input_LH + Input_LH_Center = 1001.

When the gear box moves from 80rpm to 100RPM, it only needs to move the input shaft, from BLUE (0010) to the RED= Input_LH + Input_LH_Center= 1001 position. We are defining this as a clockwise (CW) move, as that is what the physical shaft rotation is:
Note: in case this assumption is backwards, please comment this clockwise/ counterclockwise (CW/CCW) well in the code, so it will be easy to reverse if the assumption is wrong. 
******** ADD LINK TO YOUTUBE VIDEO ONCE UPLOADED******

For the move from 100 t0 125 rpm, again only the input shaft is involved. We move from RED= Input_LH + Input_LH_Center= 1001, to YELLOW = Input_RH = 0100. We are again defining thiy as a clockwise rotation.

For the change from 80 to 100 rpm, the input shaft turns from the YELLOW = Input_RH = 0100, **back **to Blue = Input_Center = 0010. This we are defining as a counterclock wise (CCW) rotation, so for this move, we need to energise OUTPUT4 = REVERSE_DIR before energising OUTPUT3. Once that first shaft has reached position Blue = Input_Center = 0010, the COMP stops it and commands the move of the mid shaft from Blue = Input_Center = 0010 to RED= Input_LH + Input_LH_Center= 1001. This is again a CW move.

Any combination of starting gearbox ratio and commanded ratio needs to be possible, so the COMP needs to be able to work out from any starting position, which shaft needs to turn in which direction to acheive the commanded speed.

*** Note there is also the OUTPUT0 - MOTOR_MID_POS which has to be commanded under certain conditions, but I still need to research what those conditions were.***



