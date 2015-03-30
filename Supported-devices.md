There are drivers for at least the following devices (please let me know when you find more):

# Trackers

* Ascension Flock-of-birds (either running through one serial port, or with each sensor connected to its own serial port). This driver (and the other tracker drivers) resets the tracker in case of power cycle, serial disconnect or other flukes. Do not use this driver on a Nest of Birds because it will burn out the transmitter drive circuitry (see email from Kyle Smith).
* Polhemus Fastrak tracker and 3Space trackers on several architectures, Liberty and LibertyHS tracker under at least Linux. The Patriot tracker is supported using the Liberty driver. G4 Powertrack.
* InterSense IS-600 and IS-900 (using augmented Fastrak interface on any architecture).
* Other InterSense trackers (using InterSense native library, even USB-based ones); there is currently a discussion on the VRPN email list about whether the position and orientation information are returned consistently when using this interface.
* Origin Systems DynaSight tracker (with passive reflector). This driver also supports the older tracker in the SeeReal D4D stereo Display.
* Sensable Technologies PHANToM force-feedback device.
* 3rdTech HiBall-3000 Wide Area Tracker (formerly the UNC Ceiling tracker).
* Analog devices used as a tracker (Magellan, CerealBox with joysticks attached, Radamec SPI, Mouse, ...).
* Button devices used as teleporters or trackers (Global Haptics GeoOrb, ...).
* WorldViz Precision Position Tracker PPT 1.2.
* Advanced Realtime Tracking GmbH DTrack tracker, including Flystick2.
* Logitech 3D mouse.
* Crossbow RGA300 accelerometer using a serial interface.
* Immersion Microscribe.
* PhaseSpace tracking system.
* Inertialmouse and Event Mouse from Bauhaus University Weimar.
* MotionNode inertial tracking device.
* OptiTrack Motive (was NaturalPoint OptiTrack Tracking Tools) (VRPN server is built into vendor server).
* NDI Polaris optical tracking system.
* Vicon (VRPN server is built into the vendor's server).
* Novint Falcon force-feedback device.
* Microsoft Kinect (VRPN server available from http://people.ict.usc.edu/~suma/faast).
* GameTrak devices.
* PNI SpacePoint.
* Personal Space Technologies optical tracking system.
* Viewpoint Eye tracker.
* zSight tracker.
* Serial-port GPS device.
* Razer Hydra game controller.
* zSpace immersive interactive hardware and software platform (VRPN server built into vendor server).
* Wintracker III magnetic tracking system from Virtual Realities Ltd.
* YEI 3Space Sensor (and wireless 3Space sensors).

# Other devices

* The Dream Cheeky USB drum kit.
* Hillcrest Labs' Freespace devices.
* The Nintendo Wii Remote (also acting as a tracker).
* The Xbox 360 game controller.
* The 3DConnexion SpaceNavigator, SpaceExplorer, Spacemouse Pro, Navigator for Notebooks, SpaceTraveler devices, and SpaceMouseWireless (buttons and 6DOF differential analog).
* Logitech Magellan and Spaceball 6DOF motion controllers with buttons (including the Spaceball 5000).
* The Totally Neat Gadget (TNGs) from MindTel (buttons and analogs).
* DirectInput enabled joysticks (including force-feedback joysticks) on Windows (see howto). Also, DirectInput enabled rumble packs on Windows.
* Other joysticks on Windows.
* PC joysticks running under Linux.
* Various XKeys devices from P.I. Engineering: the Desktop, Professional, Jog&Shuttle, Joystick, and foot pedal.
* The Fraunhofer IMK ADBox and Fakespace Cubic Mouse.
* Global Haptics GeOrb (buttons and analogs).
* The buttons on several styles of serial mice plugged into a serial port.
* 5DT glove tracker (analog device with 5 values for the fingers plus pitch and roll). Also, the 5DT16 glove is supported along with a driver to convert the 16 analog values into button presses.
* Radamec Serial Position Interface video/movie camera tracker (unscaled zoom/focus, untested motion base).
* B&G systems CerealBox button/dial/slider/joystick controllers plugged into any server-capable machine.
* NRL ImmersionBox serial driver (support for buttons only).
* Wanda analog/button device.
* National Instruments A/D cards.
* Zaber.com's linear positioning elements.
* Mouse devices on Linux (when logged in at the console) and Windows.
* Keyboard on Windows.
* Win32 sound servers, based on the Miles SDK (obsolete), the AuSIM sound hardware, and Microsoft DirectSound.
* SGI button and dial boxes (on an SGI or other machines).
* UNC's hand-held controller (or any device with up to 5 buttons; can be plugged into the parallel port on a Linux or Windows box -- its use is deprecated, use the TNG3 instead).
* There is a VRPN tracker for the ARToolkit available from Universidad de los Andes.
* LUDL XY stages through LibUSB.
* Joystick controllers: Contour ShuttleXpress, Futaba InterLink Elite, Griffin PowerMate, Logitech Extreme 3D Pro, Saitek ST290 Pro, Microsoft SideWinder Precision 2, Microsoft SideWinder, Microsoft Xbox S (raw controller on all O/S), Microsoft Xbox 360 (raw controller on all O/S), Afterglow Ax1 For Xbox 360 (raw controller on all O/S).
* Biosciences Tools thermal-control system.
* Haydon-Kerk IDEA drives, linear-motion controllers.
* Retrolink GameCube.
* CH Products Fighterstick
