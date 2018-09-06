## Introduction

The mh400e_gearbox_sim.comp is an attempt to aid development by providing a simulation of the MH400E gearbox. This is not only practical for remote development without immediate access to the real hardware, but also lowers risk of damaging the machine, allowing to pretest some features of the "real" component in a simulated environment.

## Current State

Currently the simulator provides all control pins which allow to shift gears, in the UI control pins are identified by square LEDs. Further, it updates the status pins (round LEDs) according to the control pin values. I.e., if a shaft motor is enabled, the status pins of this shaft will change their values depending on the motor direction. So this is already pretty much the behavior that we expect to find on the real hardware.

The UI also provides a user friendly way to select the desired speed via the slider. However, we do not link the slider directly to the gearbox component, because the slider would update the spindle_speed_in_abs pin continuously while being dragged which is not what we want. Therefore it is routed through the sim component along with the "Request gear change" button, which will apply the speed from the slider to the spindle_speed_in_abs of the gearbox component when pressed.

A value change of the spindle_speed_in_abs pin on the gearbox component that is quantized to a gear that differs from the current, will initiate a gear shift. We always complete the shifting operation so that we end up in a defined state, this means that while a gear shift is ongoing, all further changes to spindle_speed_in_abs are ignored.

In the next step the sim component will do some sanity checks, making sure that the "real" comp is not trying to do something that it is not supposed to (for instance activate two shaft motors at once or something similar). Once this is done, we could add some automation code that would go through the gears and use it in combination with the sanity checks to run regression tests.

## User Interface

A PyVCP based UI is provided, for clarification a blue line splits the simulator side (on the left) and the "real" component side (on the right) in the screenshot.

![PyVCP simulation UI overview](https://raw.githubusercontent.com/wiki/jin-eld/mh400e-linuxcnc/images/mh400e_sim_ui_overview.png)

The UI will change in the course of development depending on what needs to be tested and simulated. 
The connection between the two components is provided by the `mh400e_gearbox_sim.hal` file, which also takes care of loading these components, setting up a thread and adding functions for testing.

If you sourced the `rip-environment` script from LinuxCNC in your terminal, you can run the simulation using:

`make run`