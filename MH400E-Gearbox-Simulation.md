# MH400E Gearbox Simulation
## Introduction

The mh400e_gearbox_sim.comp is an attempt to aid development by providing a simulation of the MH400E gearbox. This is not only practical for remote development without immediate access to the real hardware, but also lowers risk of damaging the machine, allowing to pretest some features of the "real" component in a simulated environment.

## Current State

Currently it is possible to control the status pins on he simulator in the way that they correspond to a certain speed setting. The "real" component polls the status pins and interprets the current gearbox speed.

The "Desired spindle speed" slider on the component side is not yet operational, but ultimately this will be the setting that should trigger a gearchange sequence on the MH400E, taking numerous requirements and constraints into account.

## User Interface

A PyVCP based UI is provided, allowing to control both, the simulated and the "real" components. For clarification a blue line splits the simulator side (on the left) and the "real" component side (on the right) in the screenshot.

![PyVCP simulation UI overview](https://github.com/jin-eld/mh400e-linuxcnc/blob/master/doc/images/mh400e_sim_ui_overview.png)

The UI will change in the course of development depending on what needs to be tested and simulated. 
The connection between the two components is provided by the `mh400e_gearbox_sim.hal` file, which also takes care of loading these components, setting up a thread and adding functions for testing.

If you sourced the `rip-environment` script from LinuxCNC in your terminal, you can run the simulation using:

`make run`