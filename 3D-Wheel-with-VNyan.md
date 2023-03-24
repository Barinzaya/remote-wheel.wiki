# Requirements
* Remote Wheel Sender (v0.3.0 or higher)
* [VNyan](https://suvidriel.itch.io/vnyan)
* [VSeeFace](https://www.vseeface.icu/); other 3D motion capture software may also work as well, as long as it can produce VMC output

These instructions assume an existing setup of VNyan and VSeeFace, and the specifics of setting them up are not covered here. Necessary configuration changes to accommodate use with the Sender will be covered here, though.

# Overview
The normal flow when using VNyan is that motion capture software (such as VSeeFace) will send tracking data to VNyan via the VMC protocol. VNyan then uses this tracking data to pose the avatar it displays.

The Remote Wheel Sender is intended to be placed in between VSeeFace and VNyan, so that it can take the tracking data produced by VSeeFace and alter it to pose the avatar's hands on the virtual wheel. Additional information can also be added (via blendshapes and/or VMC trackers), so that the 3D wheel can be rotated accordingly as well.

The Remote Wheel Sender provides configurations to accommodate two common configurations:
* The controller is connected to the same PC that runs the motion capture and avatar display (single PC).
* The controller is connected to one PC, while the motion capture and avatar display run on another PC (dual PC; referred to as the controller PC and the avatar PC below).

In the single PC case, the Sender both reads the controller input from the wheel and processes the motion tracking data using that input.

In the dual PC case, an instance of the Sender is run on each PC. On the controller PC, the Sender is used to read the controller values and send them to the avatar PC over the network. On the avatar PC, the Sender is configured to receive the wheel values via the network and use them to process the motion tracking data.

# Sender Setup (Single PC or Avatar PC)
TODO