There are drivers for at least the following devices (let us know when you find more):

# Trackers (listed alphabetically)

* [3rdTech](http://www.3rdtech.com) HiBall-3000 Wide Area Tracker (formerly the UNC Ceiling tracker).
* [Advanced Realtime Tracking GmbH](http://www.ar-tracking.de/) DTrack tracker, including Flystick2.
* Analog devices used as a tracker (Magellan, CerealBox with joysticks attached, Radamec SPI, Mouse, ...).
* [ARToolkit VRPN tracker](http://imagine.uniandes.edu.co/drupal/?q=node/8) available from Universidad de los Andes.
* [Ascension](http://www.ascension-tech.com/) Flock-of-birds (either running through one serial port, or with each sensor connected to its own serial port). This driver (and the other tracker drivers) resets the tracker in case of power cycle, serial disconnect or other flukes. _Do not use this driver on a Nest of Birds_ because it will burn out the transmitter drive circuitry (see email from Kyle Smith).
* Button devices used as teleporters or trackers (Global Haptics GeoOrb, ...).
* Crossbow RGA300 accelerometer using a serial interface.
* GameTrak devices.
* [Immersion Microscribe](http://www.immersion.com/digitizer/).
* Inertialmouse and Event Mouse from Bauhaus University Weimar.
* [InterSense](http://www.isense.com/) IS-600 and IS-900 (using augmented Fastrak interface on any architecture).
* Logitech 3D mouse.
* [Microsoft Kinect](http://www.xbox.com/en-US/kinect) (two different VRPN servers available from https://github.com/vancegroup/KVR and http://people.ict.usc.edu/~suma/faast).
* [MotionNode](http://www.motionnode.com/) inertial tracking device.
* [NDI Polaris](http://www.ndigital.com/medical/polarisfamily.php) optical tracking system.
* [Novint](http://www.novint.com/) force-feedback device.
* [OptiTrack Motive](http://www.naturalpoint.com/optitrack/products/motive/body/indepth.html) (was NaturalPoint OptiTrack Tracking Tools) (VRPN server is built into vendor server).
* [Origin Systems](http://orin.com/3dtrack/dyst.htm) DynaSight tracker (with passive reflector). This driver also supports the older tracker in the SeeReal D4D stereo Display.
* [OSVR Hacker Developer Kit](http://osvr.github.io/whitepapers/vrpn_in_osvr/)
* Other InterSense trackers (using InterSense native library, even USB-based ones); there is currently a discussion on the VRPN email list about whether the position and orientation information are returned consistently when using this interface.
* [Personal Space Technologies](http://www.ps-tech.com/) optical tracking system.
* [PhaseSpace](http://www.phasespace.com/)tracking system.
* PNI [SpacePoint](http://www.pnicorp.com/products/spacepoint-gaming).
* [Polhemus](http://www.polhemus.com) Fastrak tracker and 3Space trackers on several architectures, Liberty and LibertyHS tracker under at least Linux. The Patriot tracker is supported using the Liberty driver. G4 Powertrack.
* [Qualisys](http://www.qualisys.com) VRPN server is built in the [Qualisys Track Manager](http://www.qualisys.com/software/qualisys-track-manager) software.
* [Razer Hydra](http://store.razerzone.com/store/razerusa/en_US/DisplayHomePage) game controller.
* [Sensable Technologies](http://www.sensable.com/) PHANToM force-feedback device.
* Sensics dSight tracker.
* Sensics [zSight](http://sensics.com/products/head-mounted-displays/zsight-integrated-sxga-hmd/) tracker.
* Serial-port GPS device.
* [Vicon](http://www.vicon.com/) (VRPN server is built into the vendor's server).
* [Viewpoint](http://www.vrlogic.com/html/viewpoint_eye_tracker.html) Eye tracker.
* [Wintracker III](http://www.vrealities.com/products/magnetic/wintracker-iii) magnetic tracking system from Virtual Realities Ltd.
* [WorldViz](http://www.worldviz.com) Precision Position Tracker PPT 1.2.
* [YEI 3Space Sensor](http://www.yeitechnology.com/yei-3-space-sensor) (and wireless 3Space sensors).
* [zSpace](http://zspace.com/) immersive interactive hardware and software platform (VRPN server built into vendor server).

# Other devices (listed alphabetically)

* [3DConnexion](http://www.3dconnexion.com/) SpaceNavigator, SpaceExplorer, Spacemouse Pro, Navigator for Notebooks, SpaceTraveler devices, and SpaceMouseWireless (buttons and 6DOF differential analog).
* [5DT](http://www.5dt.com) glove tracker (analog device with 5 values for the fingers plus pitch and roll). Also, the 5DT16 glove is supported along with a driver to convert the 16 analog values into button presses.
* [B&G systems CerealBox](http://www.bgsystems.com/) button/dial/slider/joystick controllers plugged into any server-capable machine.
* Biosciences Tools thermal-control system.
* CH Products Fighterstick
* DirectInput enabled joysticks (including force-feedback joysticks) on Windows (see howto). Also, DirectInput enabled rumble packs on Windows.
* [Dream Cheeky](http://www.dreamcheeky.com/) USB drum kit.
* Fraunhofer IMK ADBox and Fakespace Cubic Mouse.
* Global Haptics GeOrb (buttons and analogs).
* Haydon-Kerk IDEA drives, linear-motion controllers.
* Hillcrest Labs' [Freespace](http://hillcrestlabs.com/products/) devices.
* Joystick controllers: Contour ShuttleXpress, Futaba InterLink Elite, Griffin PowerMate, Logitech Extreme 3D Pro, Saitek ST290 Pro, Microsoft SideWinder Precision 2, Microsoft SideWinder, Microsoft Xbox S (raw controller on all O/S), Microsoft Xbox 360 (raw controller on all O/S), Afterglow Ax1 For Xbox 360 (raw controller on all O/S).
* Keyboard on Windows.
* [Logitech](http://www.logitech.com) Magellan and Spaceball 6DOF motion controllers with buttons (including the Spaceball 5000).
* LUDL XY stages through LibUSB.
* Mouse devices on Linux (when logged in at the console) and Windows.
* [National Instruments](http://www.ni.com/) A/D cards.
* Nintendo Wii Remote (also acting as a tracker).
* [NRL](http://www.nrl.navy.mil/) ImmersionBox serial driver (support for buttons only).
* Other joysticks on Windows.
* PC joysticks running under Linux.
* Radamec Serial Position Interface video/movie camera tracker (unscaled zoom/focus, untested motion base).
* Retrolink GameCube.
* Serial mice: The buttons on several styles of serial mice plugged into a serial port.
* SGI button and dial boxes (on an SGI or other machines).
* Totally Neat Gadget (TNGs) from [MindTel](http://www.mindtel.com) (buttons and analogs).
* Xbox 360 game controller.
* UNC's hand-held controller (or any device with up to 5 buttons; can be plugged into the parallel port on a Linux or Windows box -- its use is deprecated, use the TNG3 instead).
* Wanda analog/button device.
* Win32 sound servers, based on the [Miles SDK](http://www.radgametools.com/miles.htm) (obsolete), the [AuSIM](http://www.ausim3d.com/) sound hardware, and Microsoft DirectSound.
* XKeys devices from [P.I. Engineering](http://www.piengineering.com/): the Desktop, Professional, Jog&Shuttle, Joystick, and foot pedal.
* [Zaber.com](http://www.zaber.com)'s linear positioning elements.