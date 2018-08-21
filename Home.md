# MH400E LINUXCNC Gearbox Control Component Specification

## Introduction:
The aim of this component is to implement a LinuxCNC component to control the 18 speed gearbox of a 1986 MAHO MH400E CNC machine.

## OUTPUT4 - REVERSE DIRECTION
Q:Can I always assume that in relation to where I am now, going into a higher gear is always CW and going into a lower gear is always CCW?

A: 
Short answer: No.
Long answer:
Lets look at the progress through the first four gearbox speeds. At the lowest speed (80rpm) the gear shafts are each in the lowest gear ratios:
![Explanation when the gearbox needs the reverse direction pin enabled.](https://forum.linuxcnc.org/media/kunena/attachments/2917/ExplainCWvrsCCW.gif)

the input and mid shafts are at the poistion Blue = Input_Center = 0010, while the reducer or outpur shaft is in the position Grey = Input_LH + Input_LH_Center = 1001.

When the gear box moves from 80rpm to 100RPM, it only needs to move the input shaft, which clockwise from the BLUE (0010) to the RED= Input_LH + Input_LH_Center= 1001 position. We are defining this as a clockwise (CW) move, as that is whAt the physical shaft rotation is :
Note: incase this assumption is backwards, please comment this clockwise/ counterclockwise (CW/CCW) well in the code, so it will be easy to reverse if the assumption is wrong. 
******** ADD LINK TO YOUTUBE VIDEO ONCE UPLOADED******

For the move from 100 t0 125 RPM, again only the input shaft is involved. We move from RED= Input_LH + Input_LH_Center= 1001, to YELLOW = Input_RH = 0100. This, we are again defining as a clockwise rotatation.

For the change from 80 to 100rpm, the input shaft turns from the YELLOW = Input_RH = 0100, **back **to Blue = Input_Center = 0010. This we are defining as a counterclock wise (CW rotation), so for this move, we need to energise OUTPUT4 = REVERSE_DIR. Once that first shaft has reached position Blue = Input_Center = 0010, the COMP stops it and commands the move of the mid shaft from Blue = Input_Center = 0010 to RED= Input_LH + Input_LH_Center= 1001. This is again a CW move.



