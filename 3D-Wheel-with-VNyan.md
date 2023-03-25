# Requirements
* Remote Wheel Sender (v0.3.0 or higher)
* [VNyan](https://suvidriel.itch.io/vnyan)
* [VSeeFace](https://www.vseeface.icu/); other 3D motion capture software may also work as well, as long as it can produce VMC output
* Wheel/Pedal VNyan Props (see [the vnyan directory in the repository](/barinzaya/remote-wheel/tree/main/vnyan))
* VNyan Node Graph (see [the vnyan directory in the repository](/barinzaya/remote-wheel/tree/main/vnyan))

These instructions assume an existing setup of VNyan and VSeeFace, and the specifics of setting them up are not covered here. Necessary configuration changes to accommodate use with the Sender will be covered here, though.

# Overview
The normal flow when using VNyan is that motion capture software (such as VSeeFace) will send tracking data to VNyan via the VMC protocol. VNyan then uses this tracking data to pose the avatar it displays.

The Remote Wheel Sender is intended to be placed in between VSeeFace and VNyan, so that it can take the tracking data produced by VSeeFace and alter it to pose the avatar's hands on the virtual wheel. Additional information can also be added (via blendshapes and/or VMC trackers), so that the 3D wheel can be rotated accordingly as well.

The Remote Wheel Sender provides configurations to accommodate two common configurations:
* The controller is connected to the same PC that runs the motion capture and avatar display (single PC).
* The controller is connected to one PC, while the motion capture and avatar display run on another PC (dual PC; referred to as the controller PC and the avatar PC below).

In the single PC case, the Sender both reads the controller input from the wheel and processes the motion tracking data using that input.

In the dual PC case, an instance of the Sender is run on each PC. On the controller PC, the Sender is used to read the controller values and send them to the avatar PC over the network. On the avatar PC, the Sender is configured to receive the wheel values via the network and use them to process the motion tracking data.

In both cases, when the Sender is first run, it will prompt for a default configuration to use. The options should be self-explanatory, but just in case, the options you want are:
* Single PC: `3D wheel overlay with VNyan (this PC has the controller connected and is also running VNyan)`
* Avatar PC: `3D wheel overlay with VNyan (this PC is running VNyan; the controller is connected to another PC)`
* Controller PC: `3D wheel overlay with VNyan (this PC has the controller connected; VNyan is on another PC)`

A file named `remote-wheel-sender.toml` will be created in the same directory as the Sender executable. This file can be edited in any plain text editor (e.g. Notepad, Notepad++, VS Code, etc.). This file will contain notes about what should be changed, marked with `CHANGEME`, but these changes will be covered below as well.

# Sender Controller Configuration (Single PC/Controller PC)
The default configuration provides space to configure inputs for the wheel axis, a full set of pedal axes (gas, brake, clutch), and paddle shifter buttons. You will likely want the wheel and paddle shifters, but the pedals only need to be configured if you want to use the 3D pedals as well. If you don't wish to use the pedals, you may remove them from the configuration entirely or simply leave them; the default controller name is unlikely to match any real controllers, and no network traffic will be sent as long as no matching controller is found.

For each input, the name of the controller that it should be read from, as well as which axis/button to read, should be configured.

The controller name should match the one displayed in Windows's Game Controllers dialog; note that it must match exactly, and is *case-sensitive*. The Sender application will also log any connected controllers when it is started, which gives an opportunity to copy-paste the controller name.

For axis inputs, the axis number starts at 1 and is arbitrary to an extent. The numbering *might* correspond to the standard axes (X=1, Y=2, Z=3, RX=4, RY=5, RZ=6, Slider=7, Dial=8), but this is not guaranteed to be the case. This may take a little trial and error to find the right one, unfortunately; there's currently no tool built in in the Sender to help identify the correct one. This will likely be automated when it receives a UI!

For buttons, the button number starts at 1 and should match the button number shown in the Properties dialog for the game controller, in Windows's Game Controllers list.

# Sender Network Configuration (Controller PC)
When configuring the controller PC, the IP address of the stream PC should ideally be specified so that the wheel inputs can be sent directly to the stream PC. The address that needs to be changed will be indicated by a CHANGEME note in the default configuration file. The default IP address will be 255.255.255.255, which *may* work as-is for your setup, but the IP address should ideally be specified to prevent unnecessary network traffic.

Finding the IP address of your stream PC depends on the exact version of Windows that you are running, but broadly speaking, you want to go to network settings and view the properties for your network adapter. Note that you are looking for the *local* IP address, not the *public* one. The IP address that you want will almost always be of the form `192.168.x.x`, but may also be of the form `172.16-31.x.x` or `10.x.x.x`. This IP address should be put in the Sender's configuration on the controller PC.

# Sender VMC Configuration (Single PC/Avatar PC)
The default configuration for the single/avatar PC setup has the VMC output address set to 127.0.0.1:3333; if you've changed the port on which VNyan receives VMC packets, the Sender's configuration should be changed to match.

Additionally, the default configuration for the single/avatar PC setup provides a default position for where the virtual wheel, for avatar posing purposes. However, it may not be appropriate for your avatar. You may want to adjust its position in the dialog so that the avatar's arms are in an appropriate location. You may need to finish setting up VSeeFace and VNyan so that you can see the avatar posed to be able to effectively adjust this. The position of the 3D wheel itself will be set up to match this later on. The rest of the settings *should* work as-is.

# VSeeFace Setup
Sending data with the VMC protocol must be enabled. The IP address should be set to 127.0.0.1 and the port should be set to match the VMC input port specified in the Sender's configuration on the single/avatar PC. By default, this will be port 3332. By default, the Sender application reports how many VMC packets it has received every 60 seconds. Once VSeeFace is configured for the correct address/port, the Sender application should report that it is sending packets.

You may also want to adjust the Arm Angle slider here so your arms are at your sides. The avatar's pose is used as a starting point, and so this will impact the position of the elbows when holding the wheel in VNyan.

All other settings should be able to be set as normal. Any settings that affect the tracking (e.g. body stiffness) will be passed through the Sender as-is; only the arms will be reposed.

# VNyan Setup
There are 2 major things you'll need to set up in VNyan: the prop (for the wheel itself) and the node graph (which links the inputs to the motion of the wheel/pedals).

To add the prop, click the Props dialog, then click the Add Prop button. Select the `vnprop` file for the wheel. Ensure that the linked bone is set to `World`\*, then adjust the wheel's position and rotation so that the wheel matches the avatar's hands (if posed). The position will likely be very similar to the position configured for the wheel in the Sender. When using the provided wheel prop, the Rotation correct rotation will likely be X = 270, Y = 0, Z = 0.

To add the node graph, open the Settings bar at the top, then click on Node Graphs. **If you already have a node graph, make sure to click Add New Graph at the top first, as the next step will replace the currently-selected node graph.** Then click Load in the bottom-right corner, and select the node graph file (`.json`).

\* The default configuration for the single/avatar PC also sends the position and rotation of the wheel as a VMC tracker with a serial of `Wheel`. You may also link the wheel prop to that tracker, rather than using the node graph-based rotation that the provided prop uses. The provided assets don't use this setup, as support for linking to trackers was added to VNyan after the assets were created, but this method should be considered preferred if making your own wheel prop, as it allows the wheel prop to move automatically if the wheel position in the Sender is changed.

# When Not Racing
If you do a mix of racing streams and other streams, you may want to be able to quickly bypass the wheel tracking. The Sender application itself provides no convenient option for disabling the arm posing while it is running, and when it isn't running, VNyan won't receive tracking data.

The simplest way to switch back to a non-racing pose is to **switch VSeeFace to send its tracking data directly to VNyan instead**. You may also want to hide the wheel/pedal props in VNyan. This will cause the avatar to stop holding the wheel. Note that this will also cause the wheel (and any other props) to stop reacting to input.