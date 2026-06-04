# Requirements
* Remote Wheel Sender (v0.3.0 or higher)
* [VNyan](https://suvidriel.itch.io/vnyan) (v1.5 or higher)

These instructions assume an existing setup of VNyan, and the specifics of setting it up is not covered here. Necessary configuration changes to accommodate use with the Sender will be covered here, though.

# Overview
When using VNyan as a standalone application, it is able to handle performing tracking for the avatar itself. With VNyan v1.5 or later, props also have the ability to act as an IK target for the avatar, meaning that the avatar's hands (or feet) can be "attached" to the prop and follow it. This allows for a wheel setup with significantly less fuss than the older [VNyan + VSeeFace setup](https://github.com/Barinzaya/remote-wheel/wiki/3D-Wheel-with-VNyan-and-VSeeFace).

When the Sender is first run, it will prompt for a default configuration to use. The options should be self-explanatory, but just in case, the option you want is: `3D wheel overlay with standalone VNyan`

A file named `remote-wheel-sender.toml` will be created in the same directory as the Sender executable. This file can be edited in any plain text editor (e.g. Notepad, Notepad++, VS Code, etc.). This file will contain notes about what should be changed, marked with `CHANGEME`, but these changes will be covered below as well.

# Sender Configuration
The default configuration provides space to configure inputs for a wheel axis and shift up/down paddles buttons. For each input, the name of the controller that it should be read from, as well as which axis/button to read, should be configured.

The controller name should match the one displayed in Windows's Game Controllers dialog; note that it must match exactly, and is *case-sensitive*. The Sender application will also log any connected controllers when it is started, which gives an opportunity to copy-paste the controller name.

For axis inputs, the axis number starts at 1 and is arbitrary to an extent. The numbering *might* correspond to the axes (X=1, Y=2, Z=3, RX=4, RY=5, RZ=6, Slider=7, Dial=8) visible in the Game Controllers dialog, but this may not be the case. This may take a little trial and error to find the right one, unfortunately; there's currently no tool built in in the Sender to help identify the correct one. I'll make a better one with a UI eventually, I promise\*!

For buttons, the button number starts at 1 and should match the button number shown in the Properties dialog for the game controller, in Windows's Game Controllers list.

Additionally, if you've changed VNyan's OSC receiver port (under Menu > Settings > Misc) from the default 28569 or you're using a dual PC setup, see below.

\* Promise not legally binding.

## If Using a Dual PC Setup
The Sender needs to be run on the game PC/the PC with the controller. If VNyan is running on a separate PC, then the IP address of the VNyan PC needs to be specified so that the wheel inputs can be sent to it. The address that needs to be changed will be indicated by a CHANGEME note in the default configuration file.

Finding the IP address of your VNyan PC depends on the exact version of Windows that you are running, but broadly speaking, you want to go to network settings and view the properties for your network adapter. Note that you are looking for the *local* IP address, not the *public* one. The IP address that you want will usually be of the form `192.168.x.x`, but may also be of the form `172.16-31.x.x` or `10.x.x.x`. This IP address should be put in the Sender's configuration, along with the OSC receiver port.

As an example, if the VNyan PC's IP address is `192.168.1.123` and VNyan's OSC receiver port is set to 28569 (the default), then in the Sender configuration, you should have:
```toml
[osc]
output.address = "192.168.1.123:28569"
```

# VNyan Setup
First, check that VNyan is receiving data from the Sender. With both VNyan and the Sender running and the wheel connected, move the wheel slightly to ensure that its position is sent, then check the Monitor window in VNyan. Under the Parameters section (you'll need to scroll past Blendshapes), you should see a `wheelinput` parameter, with a value between -1 and +1 (0 being centered). This parameter should visibly update if you turn the wheel.

If that's working, you'll need two things to get the wheel turning in VNyan:
* A node graph to pose the fingers and adjust the hand positioning.
* A properly-configured wheel prop.

## Node Graph

1. Download [the node graph for the wheel](https://github.com/Barinzaya/remote-wheel/blob/main/vnyan/Wheel2.json).
2. In VNyan, open the Node Graphs window.
3. **Make sure that you're looking at an empty graph**; (click "Add new graph" in the top left if not).
4. Click Load in the bottom right of the Node Graphs window.
5. Select the downloaded `Wheel2.json`.

This node graph has a block labeled Configuration near the top, with a few values that are intended to be configurable and a message describing what each one does. There's a (much larger) block to the right of that with poses for each individual finger that can be adjusted if needed. All changes to these values should be visible in real-time once the wheel prop is added.

## Wheel Prop

1. Download [the basic wheel prop](https://github.com/Barinzaya/remote-wheel/blob/main/vnyan/Wheel2.vnprop).
2. In VNyan, open the Props window.
3. Click Add Prop in the bottom left.
4. Select the downloaded wheel prop.
5. The wheel prop should now be selected.
6. Set the wheel prop's Linked Bone to World (the default is Head).
7. Adjust the position, rotation, and scale as appropriate. The avatar's hands should have already snapped to it (you can adjust the exact positioning of the hand in the node graph's configuration section).

If the Sender is running and the node graph from the previous step has been added, the wheel should be working!

When you're done using the wheel, you can just hide the prop and the avatar's hands will go back to normal. The node graph will also stop posing the avatar's fingers.

# Custom Wheel
If you have a custom wheel you'd like to use, the Unity package for the example wheel [is available](https://github.com/Barinzaya/remote-wheel/blob/main/vnyan/Wheel2.unitypackage). Import it into your Unity project (import the VNyan SDK into the project first if you haven't already). The scene provided is the one that was used to create the example wheel prop. Some things to note:

* You can delete the `BasicWheel` inside of `Rotation` and replace it with your own model. Make sure that it's facing the same direction (as if +Y is up and +Z is the steering column).
* You may want to move `LeftGripRoot` and `RightGripRoot` to match the size of the wheel. They should be positioned along the outer edges of the wheel on their respective sides.
  * Don't move their `LeftGrip`/`RightGrip` child; the position and rotation of the child objects will be overwritten by the hand position in the configuration.

Extra features (paddles, buttons, etc.) can be made to visibly move as well, without needing any modifications to node graph. The example wheel has moving shift paddles as an example. You can configure the Sender to send additional inputs to VNyan as parameters in the same way that the default configuration sends the wheel input and shift paddles, and those parameters can be tied to parameters in a Unity Animator by adding the VNyan SDK's `Anim Param Link` component to connect the VNyan parameter to the Animator parameter. From there, you can use that Animator parameter as you normally would to control animations.

There isn't currently a framework for animating the avatar's fingers/hands for such things, though. Maybe someday.

# Known Issues

The hand IK lags behind body movements slightly, so if you turn your body very quickly the hands might clip into the wheel slightly. This appears to be entirely in VNyan's jurisdiction as far as I can tell.