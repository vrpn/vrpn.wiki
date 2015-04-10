An application uses one or more VRPN devices by creating one or more VRPN application objects. Examples and descriptions of currently-implemented client-side application objects include vrpn_Tracker_Remote, vrpn_Poser_Remote, vrpn_Button_Remote, vrpn_Analog_Remote, vrpn_Analog_Output_Remote, vrpn_Dial_Remote, vrpn_ForceDevice_Remote, vrpn_Imager_Remote, and vrpn_Sound_Remote. Each type of object has its own include file (vrpn_Tracker.h and so on), but all are found in both the client-side and server-side VRPN libraries. General information is provided below, followed by specific information on each object type.

The name of application (client) objects all begin with vrpn_ and all end with _Remote. The base class for the object (from which both client and server objects are derived) lacks the _Remote. Server objects have names specific to the device or class of devices that they serve (for example, _Fastrak for a certain kind of tracker).

Objects of each type are normally created by calling their constructor and passing the name of the device you wish to open. The name includes the local name and the name of the machine on which the device is found. For example, to open the device called Tracker0 on the machine ioceiling.cs.unc.edu, you would do the following:

    #include <vrpn_Tracker.h>
    vrpn_Tracker_Remote	myTracker("Tracker0@ioglab.cs.unc.edu");

For object types vrpn_Tracker_Remote, vrpn_Analog_Remote, vrpn_Dial_Remote, and vrpn_Button_Remote the application defines a callback function to the object. This function is called whenever a new data value is received from the device. For trackers, this callback records new tracker reports. For buttons, it reports when a button is pressed or released. Each update includes (by default) the local time at which the value changed.

For object types vrpn_Analog_Output_Remote, vrpn_Poser_Remote, vrpn_ForceDevice_Remote, and vrpn_Sound_Remote, the application calls member functions to provide commands to the remote device. VRPN handles packaging the requests and sending them to the remote device.

# Example programs:

Examples of using each type of remote device listed above can be found on the descriptions below.

John Stone from the Beckman Institute provided several examples of using a Phantom (vrpn_Tracker, vrpn_Button, vrpn_ForceDevice), including hooking these to openGL programs under Irix. These can be found in the client_src/haptic directory of the source code tree.

## mainloop() -- important to call this!

For all object types, the code should call the object's mainloop() member function once each time through the program's main loop. It is at this time that the incoming network buffers are checked and application callbacks are called, once for each incoming message. Also, for outgoing network connections, this is when the data are actually put on the wire.  (It probably would have been better to have named this function "poll()", based on the way it is used.)

In the future, shared-memory or multi-threaded VRPN connections may be created. For these, the callbacks may be called in the remote system as soon as the member function is called on the local system. For this reason, the semantics of the callback handlers is that they will be called sometime from when the member function creating the message is called until the next time mainloop() finishes on the object.

## Text messages

See the vrpn text message page for a description of how to change or turn off the printing of VRPN text messages.

# vrpn_Tracker_Remote

## Type definitions

Positions from all trackers in VRPN are reported in meters. Velocities
are reported in meters/second. Accelerations are reported in
meters/second/second. These are all reported in three-element double
arrays in the order (X=0, Y=1, Z=2). They are translated into this
format from the native format for each device.

Orientations from all trackers in VRPN are reported in quaternions (see
[note on Quaternions](#quat)) in four-element double arrays in the order
(X=0, Y=1, Z=2, W=3). They are translated into this format from the
native format for each device.

## Selections from the \#include file

    // User routine to handle a tracker position update.  This is called when
    // the tracker callback is called (when a message from its counterpart
    // across the connection arrives).

    typedef struct {
        struct timeval  msg_time;   // Time of the report
        long        sensor;     // Which sensor is reporting
        double      pos[3];     // Position of the sensor
        double      quat[4];    // Orientation of the sensor
    } vrpn_TRACKERCB;

    typedef void (*vrpn_TRACKERCHANGEHANDLER)(void *userdata,
                         const vrpn_TRACKERCB info);

    // User routine to handle a tracker velocity update.  This is called when
    // the tracker callback is called (when a message from its counterpart
    // across the connection arrives).

    typedef struct {
        struct timeval  msg_time;   // Time of the report
        long        sensor;     // Which sensor is reporting
        double      vel[3];     // Velocity of the sensor
        double      vel_quat[4];    // Delta Orientation of the sensor
    } vrpn_TRACKERVELCB;

    typedef void (*vrpn_TRACKERVELCHANGEHANDLER)(void *userdata,
                             const vrpn_TRACKERVELCB info);

    // User routine to handle a tracker acceleration update.  This is called when
    // the tracker callback is called (when a message from its counterpart
    // across the connection arrives).

    typedef struct {
        struct timeval  msg_time;   // Time of the report
        long        sensor;     // Which sensor is reporting
        double      acc[3];     // Acceleration of the sensor
        double      acc_quat[4];    // Delta Delta Orientation of the sensor
    } vrpn_TRACKERACCCB;

    typedef void (*vrpn_TRACKERACCCHANGEHANDLER)(void *userdata,
                             const vrpn_TRACKERACCCB info);

    //The above routines only deal with the sensor to tracker transform. The routines
    //handle the tracker to room transform, unit to sensor transform, and the trackers
    // workspace (working volume). These currently come from the vrpn_Tracker.cfg on
    // VRPN server or client. Have this set properly on the VRPN servers allows your
    // application to run on different trackers without having to change any code or
    // recompile!

    // tracker to room (currently come from vrpn_Tracker.cfg file)

    typedef struct {
            struct timeval  msg_time;       // Time of the report
            double  tracker2room[3];        // position offset
            double  tracker2room_quat[4];   // orientation offset
    } vrpn_TRACKERTRACKER2ROOMCB;

    typedef void (*vrpn_TRACKERTRACKER2ROOMCHANGEHANDLER)(void *userdata,
                                            const vrpn_TRACKERTRACKER2ROOMCB info);

    // unit to sensor (currently comes from vrpn_Tracker.cfg file)
    // this xfrom is from the sensor to the object you really care about in your
    // virtual work (like user's head or hand, etc.)

    typedef struct {
            struct timeval  msg_time;       // Time of the report
            long    sensor;                 // Which sensor this is the xform for
            double  unit2sensor[3];        // position offset
            double  unit2sensor_quat[4];   // orientation offset
    } vrpn_TRACKERUNIT2SENSORCB;

    typedef void (*vrpn_TRACKERUNIT2SENSORCHANGEHANDLER)(void *userdata,
                                            const vrpn_TRACKERUNIT2SENSORCB info);

    // workspace (aka working volume). Currently comes from vrpn_Tracker.cfg file
    typedef struct {
            struct timeval  msg_time;       // Time of the report
            double workspace_min[3];        // minimum corner of box (tracker CS)
            double workspace_max[3];        // maximum corner of box (tracker CS)
    } vrpn_TRACKERWORKSPACECB;

    typedef void (*vrpn_TRACKERWORKSPACECHANGEHANDLER)(void *userdata,
                                            const vrpn_TRACKERWORKSPACECB info);

    // Your application can call these method on vrpn_Tracker_Remote

    class vrpn_Tracker_Remote: public vrpn_Tracker {

      public:

            // The name of the tracker to connect to
            vrpn_Tracker_Remote(char *name);

            // request room from tracker xforms
            int request_t2r_xform(void);

            // request all available sensor from unit xforms
            int request_u2s_xform(void);

            // request workspace bounding box
            int request_workspace(void);

            // This routine calls the mainloop of the connection it's on
            virtual void mainloop(void);

            // **** to register handlers for ALL sensors: ****
            // (un)Register a callback handler to handle a position change

            virtual int register_change_handler(void *userdata,
                    vrpn_TRACKERCHANGEHANDLER handler);

            virtual int unregister_change_handler(void *userdata,
                    vrpn_TRACKERCHANGEHANDLER handler);

            // (un)Register a callback handler to handle a velocity change

            virtual int register_change_handler(void *userdata,
                    vrpn_TRACKERVELCHANGEHANDLER handler);

            virtual int unregister_change_handler(void *userdata,
                    vrpn_TRACKERVELCHANGEHANDLER handler);

            // (un)Register a callback handler to handle an acceleration change

            virtual int register_change_handler(void *userdata,
                    vrpn_TRACKERACCCHANGEHANDLER handler);

            virtual int unregister_change_handler(void *userdata,
                    vrpn_TRACKERACCCHANGEHANDLER handler);

            // (un)Register a callback handler to handle a tracker2room change

            virtual int register_change_handler(void *userdata,
                    vrpn_TRACKERTRACKER2ROOMCHANGEHANDLER handler);

            virtual int unregister_change_handler(void *userdata,
                    vrpn_TRACKERTRACKER2ROOMCHANGEHANDLER handler);

            // (un)Register a callback handler to handle a unit2sensor change

            virtual int register_change_handler(void *userdata,
                    vrpn_TRACKERUNIT2SENSORCHANGEHANDLER handler);

            virtual int unregister_change_handler(void *userdata,
                    vrpn_TRACKERUNIT2SENSORCHANGEHANDLER handler);

            // **** to register handlers for specific sensors: ****
            // (un)Register a callback handler to handle a position change

            virtual int register_change_handler(void *userdata,
                    vrpn_TRACKERCHANGEHANDLER handler, int sensor);

            virtual int unregister_change_handler(void *userdata,
                    vrpn_TRACKERCHANGEHANDLER handler, int sensor);

            // (un)Register a callback handler to handle a velocity change

            virtual int register_change_handler(void *userdata,
                    vrpn_TRACKERVELCHANGEHANDLER handler, int sensor);

            virtual int unregister_change_handler(void *userdata,
                    vrpn_TRACKERVELCHANGEHANDLER handler, int sensor);

            // (un)Register a callback handler to handle an acceleration change

            virtual int register_change_handler(void *userdata,
                    vrpn_TRACKERACCCHANGEHANDLER handler, int sensor);

            virtual int unregister_change_handler(void *userdata,
                    vrpn_TRACKERACCCHANGEHANDLER handler, int sensor);

            // (un)Register a callback handler to handle a unit2sensor change

            virtual int register_change_handler(void *userdata,
                    vrpn_TRACKERUNIT2SENSORCHANGEHANDLER handler, int sensor);

            virtual int unregister_change_handler(void *userdata,
                    vrpn_TRACKERUNIT2SENSORCHANGEHANDLER handler, int sensor);

            // **** to get workspace information ****
            // (un)Register a callback handler to handle a workspace change

            virtual int register_change_handler(void *userdata,
                    vrpn_TRACKERWORKSPACECHANGEHANDLER handler);

            virtual int unregister_change_handler(void *userdata,
                    vrpn_TRACKERWORKSPACECHANGEHANDLER handler);
    };

## Using a vrpn\_Tracker\_Remote object

A vrpn\_Tracker\_Remote object is used by passing the name of the
tracker you want to connect to as a parameter to the constructor,
defining a callback handler that will respond to the tracker's update
messages, and then calling its mainloop() message each time through the
program's main loop. The callback handler takes care of updating the
head/hand position based on the sensor that was updated. If you are
using a tracker with multiple sensors then you may want to register a
sensor-specific handler to update the position data specific to a
particular sensor (e.g. the head sensor or hand sensor). Sensor-specific
callbacks make it easier to use the same callback function to update
different transformations. In addition to the regular "sensor2tracker"
reports that are sent as tracker updates, you may request unit2sensor
and tracker2room reports that give the transformation from head/hand
space to sensor space in the case of unit2sensor and the transformation
from tracker base space to room space however those spaces have been
defined. The tracker server reads these values from a vrpn\_Tracker.cfg
file located in the same directory as the server application.
Additionally, you may access local values for these transformations that
are read in by the vrpn\_Tracker\_Remote constructor from a local
vrpn\_Tracker.cfg file. These local values do not change when remote
values are requested. To get remote transformations you register a
callback handler and use the request\_t2r\_xform() and
request\_u2s\_xform() to tell the server to send the tracker2room and
unit2sensor transforms. The request\_u2s\_xform() function will cause
the tracker to send reports for all sensors. To access local values call
the get\_local\_t2r() or get\_local\_u2s() functions passing them the
addresses to which you want the values written.

## vrpn\_Tracker.cfg file:

The vrpn\_Tracker.cfg file may also contain the extents of the tracker
workspace. This may be retrieved by registering the appropriate callback
and calling the request\_workspace() function.

\
 format of the vrpn\_Tracker.cfg file:

> "tracker name"\
>  "room from tracker translation (x,y,z)"\
>  "room from tracker quaternion (x,y,z,w)"\
>  "workspace (xmin,ymin,zmin) (xmax,ymax,zmax)"\
>  "number of sensors, n"\
>  "sensor \# = which sensor"\
>  "sensor from unit translation (x,y,z)"\
>  "sensor from unit quaternion (x,y,z,w)"\
>  ... (etc. for all n sensors)\
>  ... (etc. for as many trackers as you want to specify)

    ---- example entry for a tracker in the vrpn_Tracker.cfg file:

    Phantom@phantom3
    0.0 0.0 -1.4
    0.0 0.0 0.0 1.0
    -0.2 -0.2 -0.1 0.2 0.2 0.2
    1
    0
    0.0 0.0 0.0
    0.0 0.0 0.0 1.0

    ---- end of example

Comments in the file are allowed. They follow the '\#' character.\
 Abritrary Text(ie. more comments) at the end of the file is also
allowed. VRPN only read up to the point where it\
 find the tracker information it's looking for, then stops.

Note: In this example, the user's head is the base origin for graphics
so this is our 'room' origin. To make the virtual hand appear in front
of the head we translate the hand by 1.4 meters (hence the -1.4 Z
translation to go from the tracker coordinate system to the room
coordinate system). This is kind of a confusing application because the
user's head is not actually fixed in a room but the origin (viewpoint)
used in the graphics may be fixed as long as the screen doesn't move.

## Simple Example Program

Here is a simple example program that just prints the new position of
each sensor as the reports arrive:

    /*
    My first vrpn client - vrpnHelloWorld
    If you want to transform a CAMERA, VIEWPOINT or HMD, instead of an displayed object,
    you need to invert the transform, since
    vrpn returns the transform sensor to tracker/base/emitter transform.

    // NOTE: a vrpn tracker must call user callbacks with tracker data (pos and
    //       ori info) which represent the transformation xfSourceFromSensor.
    //       This means that the pos info is the position of the origin of
    //       the sensor coord sys in the source coord sys space, and the
    //       quat represents the orientation of the sensor relative to the
    //       source space (ie, its value rotates the source's axes so that
    //       they coincide with the sensor's)
    */

    #include <stdlib.h>
    #include <stdio.h>
    #include <vrpn_tracker.h>

    /*****************************************************************************
     *
       Callback handler
     *
     *****************************************************************************/

    void    VRPN_CALLBACK handle_tracker(void *userdata, const vrpn_TRACKERCB t)
    {
      //this function gets called when the tracker's POSITION xform is updated

      //you can change what this callback function is called for by changing
      //the type of t in the function prototype above.
      //Options are:
      //   vrpn_TRACKERCB              position
      //   vrpn_TRACKERVELCB           velocity
      //   vrpn_TRACKERACCCB           acceleration
      //   vrpn_TRACKERTRACKER2ROOMCB  tracker2room transform
      //                                 (comes from local or remote
      //                                  vrpn_Tracker.cfg file)
      //   vrpn_TRACKERUNIT2SENSORCB   unit2sensor transform (see above comment)
      //   vrpn_TRACKERWORKSPACECB     workspace bounding box (extent of tracker)

      // userdata is whatever you passed into the register_change_handler function.
      // vrpn sucks it up and spits it back out at you. It's not used by vrpn internally

      printf("handle_tracker\tSensor %d is now at (%g,%g,%g)\n",
         t.sensor,
         t.pos[0], t.pos[1], t.pos[2]);
    }

    //****************************************************************************
    //
    //   Main function
    //
    //****************************************************************************

    int main(int argc, char *argv[])

    {       int     done = 0;
            vrpn_Tracker_Remote *tkr;

            // Open the tracker

            tkr = new vrpn_Tracker_Remote("Tracker0@ioglab");
            // Set up the tracker callback handler

            tkr->register_change_handler(NULL, handle_tracker);

        // the handle_tracker fucntion will be called whenever the
        // tracker position for ANY of the tracker's sensors are updated.
        // if you are interested in only specific sensors (this should be
        // the most common case), use this method instead:

        // tkr->register_change_handler(NULL, handle_tracker,2);
        // handle_tracker will be called only when sensor #2 is updated.


            //
            // main interactive loop
            //

            while ( ! done ) {
                    // Let the tracker do it's thing
                    // It will call the callback funtions you registered above
                    // as needed

                    tkr->mainloop();
            }
    }   //main

## Callback functions

The vrpn\_Tracker\_Remote class provides information on changes in the
tracker sensors' position and orientation by calling a user callback
function. It is also possible to register handlers for velocity and
acceleration information by passing different callback pointer types to
the overloaded member function that registers change handlers. The
application gives the function that should handle the data, and also a
pointer to a block of user data that the callback routine needs in order
to handle the data. For example, if the callback function was supposed
to fill in a certain transformation matrix based on the callback
information then a pointer to the tranformation matrix might be passed
as user data. If the callback handler was going to affect some object, a
pointer to the object would be passed. In this case, the handler
function would typecast the 'void \*userdata' pointer to the correct
type for the user data. If more than one data item is to be passed, they
should be placed into a structure and a pointer to the structure passed
as user data.

Warning! You should not normally place your rendering loop (or any other
heavy computation) inside the tracker callback. If you do, there will
likely be another tracker message by the time you have finished the
computation. This will cause the program to enter an infinite loop and
never return from the mainloop() call to the tracker. This is because
there is a new report from the tracker after each call to the handler
for the message.

## Using a tracker when the application's main loop is slow

Trackers use unreliable (UDP as of 2/24/98) transmission for their
updates. They report these updates at some frequency, perhaps 60-100
times per second. If the application does not call mainloop() on its
vrpn\_Tracker\_Remote object frequently enough, the incoming buffer
fills up and some of these messages are not delivered. Unfortunately,
UDP discards the later packets and keeps the oldest ones. This has the
effect of introducing latency equal to the application's main loop time
when that time is much slower than the tracker report time. To get
around this, the application should make sure that it gets a *new*
report each time through its main loop. It can do this by purging all of
the old reports (through a call to mainloop()) and then reading until a
new report comes in. A code fragment showing how this might be done is
given here:

    #include <stdlib.h>
    #include <stdio.h>
    #include <vrpn_Tracker.h>


    static  int     got_report;     // Tells when a new report has come in

    /*****************************************************************************
     *
     Callback handler
     *
     *****************************************************************************/

    void    handle_tracker(void *userdata, const vrpn_TRACKERCB t)
    {
            static  int     count = 0;
            // XXX Fill in a data structure to be used by the program here
            got_report = 1; // Tell the main loop that we got another report
    }

    int main(int argc, char *argv[])
    {       int     done = 0;
            vrpn_Tracker_Remote *tkr;

            // Open the tracker
            tkr = new vrpn_Tracker_Remote("Tracker0@ioglab");

            // Set up the tracker callback handler
            tkr->register_change_handler(NULL, handle_tracker);

            /*
            * main interactive loop
            */
            while ( ! done ) {
                    // Purge all of the old reports
                    tkr->mainloop();

                    // Make sure that we get a new report
                    got_report = 0;
                    while (!got_report) { tkr->mainloop(); }

                    // XXX The application uses the new report here
                    sleep(5);       // Slow main loop
            }

    } /* main */

## A note on quaternions:

The quaternion angle representation stores the orientation as a
four-vector, where the first three values specify the axis around which
the rotation occurs and the fourth specifies the amount of rotation. The
whole vector is normalized. This matches UNC's *quatlib* format. Quatlib
source code is included in recent VRPN releases; it shows up in a *quat*
directory, alongside the *vrpn* and *vrpn\_html* directories. The safest
way to get transformation matrices or Euler angles is using the built-in
quatlib routines. The most helpful may be *q\_to\_ogl\_matrix()*, which
converts the native quaternion from VRPN into an OpenGL matrix. Together
with the position (which is a translation), the two can be added into
the matrix stack as follows:

    void handleSensor2Tracker(void *userdata, const vrpn_TRACKERCB info) {
        double orient[16];
        glTranslated(info.pos[0], info.pos[1], info.pos[2]);
        q_to_ogl_matrix(orient, info.quat);
        glMultMatrixd(orient);
    }

An excerpt from the README follows:

This directory contains the source and test files for the quaternion library, libquat.a. It is based on Warren Robinett's adapted version of Ken Shoemake's code, as seen in Shoemake's 1985 SIGGRAPH paper.

For those not familiar with quaternions, they are a concise and efficient way of describing rotations and orientations of three-dimensional objects. (Two good references for this subject are Ken Shoemake's 1985 SIGGRAPH papers "Quaternion Calculus for Animation" and "Animating Rotation with Quaternion Curves" in the '85 proceedings.)

The library is built on Ken Shoemake's code (as presented in the appendix of the first paper listed above) and implements the most common quaternion functions, as well as some more obscure ones. In particular, there are conversion routines between vectors, matrices and quaternions, as well as various vector and matrix operations.

Permission to use this code is granted to non-commercial organizations provided that acknowledgement of the authors and funding agencies is given.

Documentation on individual routines is in quat.h.

See header of quat.c and quat.h for more info.

# vrpn_Poser_Remote

The vrpn\_Poser\_Remote class specifies a position and orientation to
which a motion platform should go. It is the inverse of a
vrpn\_Tracker\_Remote (which tells where a tracked object has moved to).
Servers that include tracked objects and can also set the positions of
these objects will implement both the Tracker and Poser interfaces. User
code will control the object's position using the Poser interface and
listen for reports of new positions on the Tracker interface.

## Selections from the \#include file

    //------------------------------------------------------------------------------------
    // Client Code

    // Open a poser that is on the other end of a connection for sending updates to it.
    class vrpn_Poser_Remote: public vrpn_Poser {
     public:
       // The name of the poser to connect to, including connection name,
       // for example "poser@magnesium.cs.unc.edu". If you already
       // have the connection open, you can specify it as the second parameter.
       // This allows both servers and clients in the same thread, for example.
       // If it is not specified, then the connection will be looked up based
       // on the name passed in.
       vrpn_Poser_Remote (const char* name, vrpn_Connection* c = NULL);

       // unregister all of the handlers registered with the connection
       virtual ~vrpn_Poser_Remote (void);

       // This routine calls the mainloop of the connection it's on
       virtual void mainloop();

       // Routines to set the state of the poser
       int request_pose(struct timeval t,
                        vrpn_float64 position[3],
                        vrpn_float64 quaternion[4]);
       int request_pose_velocity(struct timeval t,
                                 vrpn_float64 position[3],
                                 vrpn_float64 quaternion[4],
                                 vrpn_float64 interval);
    };

## Using a vrpn\_Poser\_Remote

A vrpn\_Poser\_Remote object is used by passing the name of the poser
you want to connect to as a parameter to the constructor and then
calling its mainloop() message each time through the program's main
loop. While active, the poser device is controlled by setting the
position or velocity. The position is sent using *request\_pose()*. The
poser clips the request to its active region and then moves to this
location. The velocity is sent using *request\_pose\_velocity()*.

# vrpn_Button_Remote

## Selections from the \#include file

    // User routine to handle a change in button state.  This is called when
    // the button callback is called (when a message from its counterpart
    // across the connetion arrives).

    typedef struct {
        struct timeval  msg_time;   // Time of button press/release
        int     button;     // Which button (numbered from zero)
        int     state;      // New state (0 = off, 1 = on)
    } vrpn_BUTTONCB;
    typedef void (*vrpn_BUTTONCHANGEHANDLER)(void *userdata,
                         const vrpn_BUTTONCB info);

    // Open a button that is on the other end of a connection
    // and handle updates from it.  This is the type of button that user code will
    // deal with.

    #define BUTTON_MOMENTARY 10
    #define BUTTON_TOGGLE_OFF    20
    #define BUTTON_TOGGLE_ON    21
    #define ALL_ID      -99

    class vrpn_Button_Remote: public vrpn_Button {
      public:
        // The name of the button device to connect to
        vrpn_Button_Remote(char *name);

        // This routine calls the mainloop of the connection it's on
        virtual void mainloop(void);

        // (un)Register a callback handler to handle a button state change
        virtual int register_change_handler(void *userdata,
            vrpn_BUTTONCHANGEHANDLER handler);
        virtual int unregister_change_handler(void *userdata,
            vrpn_BUTTONCHANGEHANDLER handler);
            //call in the remote device to set the
            //buttons to be momentary or toggle.
            //A momentery button comes on only as long as it is held down.
            //A toggle button comes on when it is pressed and then goes off when
            //it is pressed again. Use ALL_ID to set the mode for all buttons.
            int set_button_mode(int mode, int button_id);
    };

## Using a vrpn\_Button\_Remote

A vrpn\_Button\_Remote object is used by passing the name of the button
device you want to connect to as a parameter to the constructor,
defining a callback handler that with respond to the button state update
messages, and then calling its mainloop() message each time through the
program's main loop. The callback handler takes care of updated
implementing what should happen on a button press or release. Here is a
simple example program that just prints the new state of each button as
the reports arrive:

    #include <stdlib.h>
    #include <stdio.h>
    #include <vrpn_Button.h>

    /*****************************************************************************
     *
       Callback handler
     *
     *****************************************************************************/

    void    VRPN_CALLBACK handle_button(void *userdata, vrpn_BUTTONCB b)
    {
        printf("B%ld is %ld\n", b.button, b.state);
    }

    int main(int argc, char *argv[])
    {   int done = 0;
        vrpn_Button_Remote *btn;

        /* initialize the button */
        btn = new vrpn_Button_Remote("Button0@ioglab");

        // Set up the button callback handler
        btn->register_change_handler(NULL, handle_button);

    /*
     * main interactive loop
     */
    while ( ! done )
        {
        // Let the  button do its thing
        btn->mainloop();
        }

    }   /* main */

## Callback function

The vrpn\_Button\_Remote class provides information on changes in the
button states by calling a user callback function. The application gives
the function that should handle the data, and also a pointer to a block
of user data that the callback routine needs in order to handle the
data. For example, if the callback function was supposed to adjust a
certain color field based on button presses then a pointer to the color
field might be passed as user data. If the callback handler was going to
affect some object, a pointer to the object would be passed. In this
case, the handler function would typecast the 'void \*userdata' pointer
to the correct type for the user data. If more than one data item is to
be passed, they should be placed into a structure and a pointer to the
structure passed as user data.

# vrpn_Analog_Remote

An application can open an analog device, like a joystick or set of
sliders, which can send analog values back. After defining the analog
device object, analog values in different channels can be read through
callback handlers.

## Selections from the \#include file

    //----------------------------------------------------------
    //************** Users deal with the following *************

    // User routine to handle a change .  This is called when
    // the analog callback is called (when a message from its counterpart
    // across the connetion arrives).

    typedef struct {
        struct timeval  msg_time;   // Time of button press/release
        int     num_channel;        // how many channels
        double      channel[vrpn_CHANNEL_MAX];  // channel diliever analog values
    } vrpn_ANALOGCB;

    typedef void (*vrpn_ANALOGCHANGEHANDLER)(void *userdata,
                         const vrpn_ANALOGCB info);

    // Open a analog device that is on the other end of a connection
    // and handle updates from it.  This is the type of analog device
    // that user code will  deal with.

    class vrpn_Analog_Remote: public vrpn_Analog {
      public:
        // The name of the button device to connect to
        vrpn_Analog_Remote(char *name);

        // This routine calls the mainloop of the connection it's on
        virtual void mainloop(void);

        // (un)Register a callback handler to handle a button state change
        virtual int register_change_handler(void *userdata,
            vrpn_ANALOGCHANGEHANDLER handler);
        virtual int unregister_change_handler(void *userdata,
            vrpn_ANALOGCHANGEHANDLER handler);

      protected:
        typedef struct vrpn_RBCS {
            void                *userdata;
            vrpn_ANALOGCHANGEHANDLER    handler;
            struct vrpn_RBCS        *next;
        } vrpn_ANALOGCHANGELIST;
        vrpn_ANALOGCHANGELIST   *change_list;

        static int handle_change_message(void *userdata, vrpn_HANDLERPARAM p);
    };

## Using vrpn\_Analog\_Remote

A vrpn\_Analog\_Remote object is used by passing the name of the analog
device you want to connect to as a parameter to the constructor, and
then using the analog device interface to read in analog values in
different channels. Here is a simple example program that just prints
the new values of each channels as the reports arrive:

    #include <stdlib.h>
    #include <stdio.h>
    #include <vrpn_Analog.h>

    /*****************************************************************************
     *
       Callback handler
     *
     *****************************************************************************/

    void    VRPN_CALLBACK handle_analog(void *userdata, vrpn_ANALOGCB b)
    {
      for (int i=0; i< b.num_channel; i++)
       printf("Chan[%d] = %lf\n", i, b.channel[i]);
    }

    int main(int argc, char *argv[])
    {   int done = 0;
        vrpn_Analog_Remote *ana;

        /* initialize the analog */
        ana = new vrpn_Analog_Remote("analog0@ioglab");

        // Set up the analog callback handler
        ana->register_change_handler(NULL, handle_analog);

    /*
     * main interactive loop
     */
    while ( ! done )
        {
        // Let the  analog device do its thing
        ana->mainloop();
        }

    }   /* main */

# vrpn_Analog_Output_Remote

The vrpn\_Analog\_Output\_Remote class enables the client program to
specify an analog value on a server object. It is the inverse of a
vrpn\_Analog\_Remote (which tells what analog values on a server
object). Servers that include analog output objects can also implement
the vrpn\_Analog interface. User code will control the object's value
using the vrpn\_Analog\_Output\_Remote interface and listen for reports
of new positions on the vrpn\_Analog\_Remote interface.

## Selections from the \#include file

    // Open an analog device that is on the other end of a connection
    // and handle updates from it.  This is the type of analog device
    // that user code will deal with.
    class vrpn_Analog_Output_Remote : public vrpn_Analog_Output {
        public:
            // The name of the analog device to connect to
            // Optional argument to be used when the Remote should
            // listen on a connection that is already open.
            vrpn_Analog_Output_Remote(const char* name,
                                      vrpn_Connection* c = NULL);
            virtual ~vrpn_Analog_Output_Remote (void);

            // Call each time through application main loop.
            virtual void mainloop();

            // Request the analog to change its value to the
            // one specified. Returns false on failure.
            virtual bool request_change_channel_value(unsigned int chan,
                vrpn_float64 val,
                vrpn_uint32 class_of_service = vrpn_CONNECTION_RELIABLE);

            // Request the analog to change values all at once.  If
            // more values are given than we have channels, the extra
            // values are discarded. If less values are given than we
            // have channels, the extra channels are set to 0.
            // Returns false on failure.
            virtual bool request_change_channels(int num,
                vrpn_float64* vals,
                vrpn_uint32 class_of_service = vrpn_CONNECTION_RELIABLE);
    };

## Using a vrpn\_Analog\_Output\_Remote

A vrpn\_Analog\_Output\_Remote object is used by passing the name of the
server you want to connect to as a parameter to the constructor and then
calling its mainloop() message each time through the program's main
loop. While active, the analog output device is controlled by calling
*request\_change\_channel\_value()* or *request\_change\_channels()*.

# vrpn_Dial_Remote

An application can open a dial device, like a knob, which can send
differential orientation values back. This class is similar to the
vrpn\_Analog class, but it deals with dials or other orienters that can
turn forever. The same device may be treated as both an analog and a
dial by a server program; the client selects which behavior by
connecting the appropriate remote class to the server.

## Selections from the \#include file

    //----------------------------------------------------------
    // User routine to handle a change in dial values.  This is called when
    // the dial callback is called (when a message from its counterpart
    // across the connetion arrives).

    typedef struct {
        struct timeval  msg_time;   // Timestamp when change happened
        vrpn_int32      dial;       // which dial changed
        vrpn_float64    change;     // Fraction of a revolution it changed
    } vrpn_DIALCB;

    typedef void (*vrpn_DIALCHANGEHANDLER) (void * userdata, const vrpn_DIALCB info);

    // Open a dial device that is on the other end of a connection
    // and handle updates from it.  This is the type of device
    // that user code will deal with.

    class vrpn_Dial_Remote: public vrpn_Dial {
      public:
        // The name of the device to connect to.
        // Optional argument to be used when the Remote MUST listen on
        // a connection that is already open.
        vrpn_Dial_Remote (const char * name, vrpn_Connection * c = NULL);
        ~vrpn_Dial_Remote();

        // This routine calls the mainloop of the connection it's on
        virtual void mainloop();

        // (un)Register a callback handler to handle dial updates
        virtual int register_change_handler(void *userdata,
            vrpn_DIALCHANGEHANDLER handler);
        virtual int unregister_change_handler(void *userdata,
            vrpn_DIALCHANGEHANDLER handler);
    };

## Using vrpn\_Dial\_Remote

A vrpn\_Dial\_Remote object is used by passing the name of the dial
device you want to connect to as a parameter to the constructor, and
then using the dial device interface to read in values of different
dials. Here is a simple example program that just prints the new value
of each dial as the reports arrive:

    #include <stdlib.h>
    #include <stdio.h>
    #include <vrpn_Dial.h>

    /*****************************************************************************
     *
       Callback handler
     *
     *****************************************************************************/

    void    VRPN_CALLBACK handle_dial (void *, const vrpn_DIALCB d)
    {
        printf("Dial %ld spun by %lf\n", d.dial, d.change);
    }

    int main(int argc, char *argv[])
    {   int done = 0;
        vrpn_Dial_Remote *dial;

        /* initialize the dial */
        dial = new vrpn_Dial_Remote("Dial0@ioglab");

        // Set up the dial callback handler
        dial->register_change_handler(NULL, handle_dial);

        /*
         * main interactive loop
         */
        while ( ! done ) {
            // Let the dial device do its thing
            dial->mainloop();
        }
    }   /* main */

# vrpn_ForceDevice_Remote

When an application opens a force device, such as the PHANToM, it also
wants access to the position reports from the device and also any
buttons that are on the device. The application gets access to these by
opening the device with the same name as a vrpn\_Tracker\_Remote, a
vrpn\_Button\_Remote, and a
vrpn\_ForceDevice\_Remote. VRPN takes care of mapping all of these
devices to use the same connection to communicate over, and the
application can treat the three separate functions of the device
independently.

The vrpn\_ForceDevice\_Remote is the force-update part of a
force-feedback device. It specifies objects in the space of the force
device that the end effector(s) will bump against.

## Selections from the \#include file

    #define MAXPLANE 4   //maximum number of plane in the scene

    class vrpn_ForceDevice {
    public:
        void setSurfaceKspring(float k)         {SurfaceKspring = k; }
        void setSurfaceKdamping(float d)        {SurfaceKdamping =d;}
        void setSurfaceFstatic(float ks)        {SurfaceFstatic = ks;}
        void setSurfaceFdynamic(float kd)       {SurfaceFdynamic =kd;}
        void setFF_Origin(float x, float y, float z);
        void setFF_Force(float fx, float fy, float fz); // dynes
        void setFF_Jacobian(float dfxdx, float dfxdy, float dfxdz, // dynes/meter
                float dfydx, float dfydy, float dfydz,
                float dfzdx, float dfzdy, float dfzdz);
        void setFF_Radius(float r);
    };

    typedef     struct {
        struct          timeval msg_time;       // Time of the report
        float           force[3];               // force value
    } vrpn_FORCECB;
    typedef void (*vrpn_FORCECHANGEHANDLER)(void *userdata,
                                         const vrpn_FORCECB info);

    typedef struct {
            struct          timeval msg_time;       // Time of the report
            double          pos[3];                 // position of SCP
            double          quat[4];                // orientation of SCP
    } vrpn_FORCESCPCB;
    typedef void (*vrpn_FORCESCPHANDLER) (void *userdata,
                                            const vrpn_FORCESCPCB info);

    class vrpn_ForceDevice_Remote: public vrpn_ForceDevice {
    public:

        // The name of the force device to connect to
        vrpn_ForceDevice_Remote(char *name);
        void set_plane(float *p);
        void set_plane(float *p, float d);
        void set_plane(float a, float b, float c,float d);

        void sendSurface(void);
        void startSurface(void);
        void stopSurface(void);

            // vertNum normNum and triNum start at 0
            void setVertex(int vertNum,float x,float y,float z);
            // NOTE: ghost dosen't take normals,
            //       and normals still aren't implemented for Hcollide
            void setNormal(int normNum,float x,float y,float z);
            void setTriangle(int triNum,int vert0,int vert1,int vert2,
                  int norm0=-1,int norm1=-1,int norm2=-1);
            void removeTriangle(int triNum);
            // should be called to incorporate the above changes into the displayed trimesh
            void updateTrimeshChanges();
            // set the trimesh's homogen transform matrix (in row major order)
            void setTrimeshTransform(float homMatrix[16]);
        void clearTrimesh(void);

            // the next time we send a trimesh we will use the following type
            void useHcollide();
            void useGhost();

        void sendConstraint(int enable, float x, float y, float z, float kSpr);

        void sendForceField(float origin[3], float force[3],
            float jacobian[3][3], float radius);
        void sendForceField(void);
        void stopForceField();

        // This routine calls the mainloop of the connection it's own
        virtual void mainloop(void);

        // (un)Register a callback handler to handle a force change
        // and plane equation change and trimesh change
        virtual int register_change_handler(void *userdata,
            vrpn_FORCECHANGEHANDLER handler);
        virtual int unregister_change_handler(void *userdata,
            vrpn_FORCECHANGEHANDLER handler);

        virtual int register_scp_change_handler(void *userdata,
                    vrpn_FORCESCPHANDLER handler);
            virtual int unregister_scp_change_handler(void *userdata,
                    vrpn_FORCESCPHANDLER handler);

        virtual int register_error_handler(void *userdata,
            vrpn_FORCEERRORHANDLER handler);
        virtual int unregister_error_handler(void *userdata,
            vrpn_FORCEERRORHANDLER handler);
    };

## Using a vrpn\_ForceDevice\_Remote

A vrpn\_ForceDevice\_Remote object is used by passing the name of the
force device you want to connect to as a parameter to the constructor,
defining a callback handler that will respond to the force device state
update messages, and then calling its mainloop() message each time
through the program's main loop. Often, a callback handler is not
required because you usually just want to tell a force device what
forces to apply and don't need to hear back from the force device about
what forces it is applying. While active, the force device is controlled
by setting the current plane, trimesh, or force field.

The plane is sent using sendSurface(). The force device determines what
forces need to be applied to simulate the plane. startSurface() and
stopSurface() are used to activate or deactivate the force device.

You can send a triangle mesh by calls to setVertex() and
setTriangle().Similarly you can modify the mesh with calls to
setTriangle(), setVertex(), and removeTriangle(). Once you have finished
a round of adjustments and are ready for them to take effect, make a
call to updateTrimeshChanges(). clearTrimesh() behaves like
stopSurface() for a plane. After a trimesh has been sent you can set its
homogenous tranformation matrix with a call to setTrimeshTransform.

Several functions inherited from vrpn\_ForceDevice are used to set
various parameters used to simulate the plane surface such as the spring
constant and friction. If you register a handler using
register\_scp\_change\_handler you can receive messages giving the
location of the surface contact point (SCP) being used in the force
model. While the hand tracker associated with force device may report
that the hand position is actually below a virtual surface, the surface
contact point will always stay on or above the virtual surface. It may
be preferable to use the SCP rather than the hand position for graphical
display of the hand position as doing so can have a significant effect
on the perception of surface compliance.

A force field may be specified as a local approximation, analogous to a
plane for surfaces. You must specify the position at which the
approximation is valid, the force at that position and the jacobian
matrix giving the derivatives of the force field in each direction. You
must also specify a radius beyond which the approximation should not be
used (forces will automatically go to zero). This is a safety feature.
In general, you will want to use the latest position reported by the
tracker for the approximation point. To update the force field you
should call sendForceField() and to set the force field to 0 you can
call stopForceField().

The following is an example that sets up the force device to simulate a
plane defined by the equation, Y = 0.

    #include <stdlib.h>
    #include <stdio.h> #include <vrpn_ForceDevice.h>
    #include <vrpn_Tracker.h>
    #include <vrpn_Button.h>

    #define PHANTOM_SERVER "Phantom@phantom3"

    /*****************************************************************************
     *
       Callback handler
     *
     *****************************************************************************/

    void    handle_force_change(void *userdata, vrpn_FORCECB f)
    {
        static vrpn_FORCECB lr;        // last report
        static int first_report_done = 0;

        if ((!first_report_done) ||
            ((f.force[0] != lr.force[0]) || (f.force[1] != lr.force[1])
              || (f.force[2] != lr.force[2])))
           printf("force is (%f,%f,%f)\n", f.force[0], f.force[1], f.force[2]);
        first_report_done = 1;
        lr = f;
    }

    void    handle_tracker_change(void *userdata, const vrpn_TRACKERCB t)
    {
        static vrpn_TRACKERCB lr; // last report
        static float dist_interval_sq = 0.004;

        if ((lr.pos[0] - t.pos[0])*(lr.pos[0] - t.pos[0]) +
            (lr.pos[1] - t.pos[1])*(lr.pos[1] - t.pos[1]) +
            (lr.pos[2] - t.pos[2])*(lr.pos[2] - t.pos[2]) > dist_interval_sq){
                printf("Sensor %d is now at (%g,%g,%g)\n", t.sensor,
                        t.pos[0], t.pos[1], t.pos[2]);
                lr = t;
        }
    }

    void        handle_button_change(void *userdata, vrpn_BUTTONCB b)
    {
        static int count=0;
        static int buttonstate = 1;
        int done = 0;

        if (b.state != buttonstate) {
             printf("button #%ld is in state %ld\n", b.button, b.state);
             buttonstate = b.state;
             count++;
        }
        if (count > 4)
                done = 1;
        *(int *)userdata = done;
    }

    int main(int argc, char *argv[])
    {
            int     done = 0;
            vrpn_ForceDevice_Remote *forceDevice;
        vrpn_Tracker_Remote *tracker;
        vrpn_Button_Remote *button;

            /* initialize the force device */
            forceDevice = new vrpn_ForceDevice_Remote(PHANTOM_SERVER);
        forceDevice->register_change_handler(NULL, handle_force_change);

        /* initialize the tracker */
        tracker = new vrpn_Tracker_Remote(PHANTOM_SERVER);
        tracker->register_change_handler(NULL, handle_tracker_change);

        /* initialize the button */
        button = new vrpn_Button_Remote(PHANTOM_SERVER);
        button->register_change_handler(&done, handle_button_change);

            // Set plane and surface parameters
            forceDevice->set_plane(0.0, 1.0, 0.0, 0.0);
            forceDevice->setSurfaceKspring(0.8);        // spring constant - units of
                                                // dynes/cm
            forceDevice->setSurfaceKdamping(0.1);       // damping constant -
                                                    // units of dynes*sec/cm
            forceDevice->setSurfaceFstatic(0.7);        // set static friction
            forceDevice->setSurfaceFdynamic(0.3);       // set dynamic friction
            forceDevice->setRecoveryTime(10);   // recovery occurs over 10
                                                    // force update cycles
            // enable force device and send first surface
            forceDevice->startSurface();
            // main loop
            while (! done ){
                    // Let the forceDevice send its planes to remote force device
                    forceDevice->mainloop();
                // Let tracker receive position information from remote tracker
                tracker->mainloop();
                // Let button receive button status from remote button
                button->mainloop();
                    // we may call forceDevice->set_plane(...) followed by
                    //      forceDevice->sendSurface() here to change the plane
                    // for example: using position information from a tracker we can
                    //      compute a plane to approximate a complex surface at that
                    //      position and send that approximation 15-30 times per
                    //      second to simulate the complex surface
            }
        // shut off force device
            forceDevice->stopSurface();
    }   /* main */

Here is an example that displays a tetrahedron with a 10 cm radius, manipulates its mesh a little and transforms it:

    #include <stdlib.h>
    #include <stdio.h>
    #include <vrpn_ForceDevice.h>
    #include <vrpn_Tracker.h>
    #include <vrpn_Button.h>

    #define PHANTOM_SERVER "Phantom@phantom3"

    /*****************************************************************************
     *
       Callback handler
     *
     *****************************************************************************/

    void    handle_force_change(void *userdata,const vrpn_FORCECB f)
    {
            static vrpn_FORCECB lr;        // last report
            static int first_report_done = 0;

            if ((!first_report_done) ||
                ((f.force[0] != lr.force[0]) || (f.force[1] != lr.force[1])
                  || (f.force[2] != lr.force[2])))
               printf("force is (%f,%f,%f)\n", f.force[0], f.force[1], f.force[2]);
            first_report_done = 1;
            lr = f;
    }

    void    handle_tracker_change(void *userdata, const vrpn_TRACKERCB t)
    {
            static vrpn_TRACKERCB lr; // last report
            static float dist_interval_sq = 0.004;

            if ((lr.pos[0] - t.pos[0])*(lr.pos[0] - t.pos[0]) +
                (lr.pos[1] - t.pos[1])*(lr.pos[1] - t.pos[1]) +
        (lr.pos[2] - t.pos[2])*(lr.pos[2] - t.pos[2]) > dist_interval_sq){
                    printf("Sensor %d is now at (%g,%g,%g)\n", t.sensor,
                            t.pos[0], t.pos[1], t.pos[2]);
                    lr = t;
            }
    }

    void    handle_button_change(void *userdata,const vrpn_BUTTONCB b)
    {
            static int count=0;
            static int buttonstate = 1;
            int done = 0;

            if (b.state != buttonstate) {
                 printf("button #%ld is in state %ld\n", b.button, b.state);
                 buttonstate = b.state;
                 count++;
            }
            if (count > 4)
                    done = 1;
            *(int *)userdata = done;
    }

    int main(int argc, char *argv[])
    {
            int     done = 0;
            vrpn_ForceDevice_Remote *forceDevice;
            vrpn_Tracker_Remote *tracker;
            vrpn_Button_Remote *button;

            /* initialize the force device */
            forceDevice = new vrpn_ForceDevice_Remote(PHANTOM_SERVER);
            forceDevice->register_change_handler(NULL, handle_force_change);

            /* initialize the tracker */
            tracker = new vrpn_Tracker_Remote(PHANTOM_SERVER);
            tracker->register_change_handler(NULL, handle_tracker_change);

            /* initialize the button */
            button = new vrpn_Button_Remote(PHANTOM_SERVER);
            button->register_change_handler(&done, handle_button_change);

        // before we make any triangle mesh setup calls we can choose which library
        // to use, the default is ghost
        //forceDevice->useGhost();
        forceDevice->useHcollide();

        // units are in meters
        forceDevice->setVertex(0,0.0,0.1,0.0);
        forceDevice->setVertex(1,0.1,-0.1,0.1);
        forceDevice->setVertex(2,-0.1,-0.1,0.1);
        forceDevice->setVertex(3,0.0,-0.1,-0.1);

        forceDevice->setTriangle(0,0,2,1);
        forceDevice->setTriangle(1,0,1,3);
        forceDevice->setTriangle(2,0,3,2);
        forceDevice->setTriangle(3,2,3,1);

            forceDevice->setSurfaceKspring(0.8);    // spring constant - units of
                                                    // dynes/cm
            forceDevice->setSurfaceKdamping(0.001);   // damping constant -
                                                      // units of dynes*sec/cm
            forceDevice->setSurfaceFstatic(0.7);    // set static friction
            forceDevice->setSurfaceFdynamic(0.3);   // set dynamic friction

        // enable the trimesh and start displaying it
        // (this function should be called to enable each set of changes
        forceDevice->updateTrimeshChanges();

        // ---just for fun lets call some of the mesh manipulation functions
        // ---- (without really changing the tetrahedron much)

        // setting the vertex automatically adjusts all its adjacent triangles
        forceDevice->setVertex(0,0.0,0.11,0.0);

        forceDevice->removeTriangle(3);
        forceDevice->setTriangle(3,2,3,1);
        forceDevice->updateTrimeshChanges();

        // if you just set the triangle,
        // it is effectively the same as removing it and then setting it
        forceDevice->setTriangle(3,2,3,1);
        forceDevice->updateTrimeshChanges();
        // -------------------------------------------------------------------

        // now move the trimesh a centermeter along each axis
        /* setTrimeshTransform takes an array of 16 floates that describes
           a homogenous transformation matrix in row major order,
           NOTE that this resets the transform for the trimesh, instead
           of multiplying it */
        float xFormMatrix[16] = {1.0,0,0,.01,
                     0,1.0,0,.01,
                     0,0,1.0,-.01,
                     0,0,0.0,1.0};
        forceDevice->setTrimeshTransform(xFormMatrix);

            // main loop
            while (! done ){
                    // Let the forceDevice send its data to remote force device
                    forceDevice->mainloop();
                    // Let tracker receive position information from remote tracker
                    tracker->mainloop();
                    // Let button receive button status from remote button
                    button->mainloop();
            }

            // turn off the haptic display of the trimesh
            forceDevice->clearTrimesh();
    }   /* main */

    ----------------------------------------------------------------------------------------

    Here is an example that makes a nice 3D sinusoidal force field:
    (note: As a safety feature, forces are only enabled (by the client) when
    the button is pressed)

    #include <stdlib.h>
    #include <stdio.h>
    #include <vrpn_ForceDevice.h>
    #include <vrpn_Tracker.h>
    #include <vrpn_Button.h>

    #define PHANTOM_SERVER "Phantom@phantom3"

    /*****************************************************************************
     *
       Callback handler
     *
     *****************************************************************************/

    void    handle_force_change(void *userdata, const vrpn_FORCECB f)
    {
      static vrpn_FORCECB lr;        // last report
      static int first_report_done = 0;

      if ((!first_report_done) ||
        ((f.force[0] != lr.force[0]) || (f.force[1] != lr.force[1])
          || (f.force[2] != lr.force[2]))) {
        //printf("force is (%f,%f,%f)\n", f.force[0], f.force[1], f.force[2]);
      }

      first_report_done = 1;
      lr = f;
    }

    void    handle_tracker_change(void *userdata, const vrpn_TRACKERCB t)
    {
      static vrpn_TRACKERCB lr; // last report
      static float dist_interval_sq = 0.004;
      float *pos = (float *)userdata;

      if ((lr.pos[0] - t.pos[0])*(lr.pos[0] - t.pos[0]) +
        (lr.pos[1] - t.pos[1])*(lr.pos[1] - t.pos[1]) +
        (lr.pos[2] - t.pos[2])*(lr.pos[2] - t.pos[2])  dist_interval_sq){
        //printf("Sensor %d is now at (%g,%g,%g)\n", t.sensor,
         //       t.pos[0], t.pos[1], t.pos[2]);
        lr = t;
      }
      pos[0] = t.pos[0];
      pos[1] = t.pos[1];
      pos[2] = t.pos[2];
    }

    void    handle_button_change(void *userdata, const vrpn_BUTTONCB b)
    {
      static int buttonstate = 1;

      if (b.state != buttonstate) {
        printf("button #%ld is in state %ld\n", b.button, b.state);
        buttonstate = b.state;
      }

      *(int *)userdata = buttonstate;
    }

    int main(int argc, char *argv[])
    {

      int     done = 0;
      float pos[3];
      int     forceInEffect = 0;
      int     forceEnabled = 0;
      vrpn_ForceDevice_Remote *forceDevice;
      vrpn_Tracker_Remote *tracker;
      vrpn_Button_Remote *button;

      /* initialize the force device */
      forceDevice = new vrpn_ForceDevice_Remote(PHANTOM_SERVER);
      forceDevice-register_change_handler(NULL, handle_force_change);

      /* initialize the tracker */
      tracker = new vrpn_Tracker_Remote(PHANTOM_SERVER);
      tracker-register_change_handler((void *)pos, handle_tracker_change);

      /* initialize the button */
      button = new vrpn_Button_Remote(PHANTOM_SERVER);
      button-register_change_handler((void *)&forceEnabled, handle_button_change);

      // main loop
      while (! done )
      {
        // Let the forceDevice send its messages to remote force device
        forceDevice-mainloop();

        // Let tracker receive position information from remote tracker
        tracker-mainloop();

        // Let button receive button status from remote button
        button-mainloop();

        if (forceEnabled) {
           forceDevice-setFF_Origin(pos[0],pos[1],pos[2]);
           // units = dynes
           forceDevice-setFF_Force(cos(pos[0]*20.0*M_PI),
                            cos(pos[1]*20.0*M_PI),cos(pos[2]*20.0*M_PI));
           // set derivatives of force field:
           // units = dynes/meter
           forceDevice-setFF_Jacobian(-20.0*M_PI*sin(pos[0]*20.0*M_PI), 0, 0,
                                        0, -20.0*M_PI*sin(pos[1]*20.0*M_PI), 0,
                                        0, 0, -20.0*M_PI*sin(pos[2]*20.0*M_PI));
           forceDevice-setFF_Radius(0.02); // 2cm radius of validity
           forceDevice-sendForceField();
           forceInEffect = 1;
        }
        else if (forceInEffect){
           forceDevice-stopForceField();
           forceInEffect = 0;
        }
      }

    }   /* main */

### Callback function

The vrpn\_ForceDevice\_Remote class provides information on changes in
the force it is applying by calling a user callback function. The
application gives the function that should handle the data, and also a
pointer to a block of user data that the callback routine needs in order
to handle the data. If the callback handler was going to affect some
object, a pointer to the object would be passed. In this case, the
handler function would typecast the 'void \*userdata' pointer to the
correct type for the user data. If more than one data item is to be
passed, they should be placed into a structure and a pointer to the
structure passed as user data. For example, the force applied might be
mapped to a vector displayed on the screen. In this case we would want
to use the userdata pointer to pass the data that needs to be changed in
order to change the appearance of the vector.

### Member functions

There is an overloaded member function of the vrpn\_ForceDevice\_Remote
class that is used to set the coefficients of the plane equation
describing the plane (Ax + By + Cz + D = 0); the function is
*set\_plane()*.

There are three member functions from the base vrpn\_ForceDevice class
that are also used to set surface parameters; they set the plane &
trimesh: stiffness *setSurfaceKspring()*, damping
*setSurfaceKdamping()*, static friction *setSurfaceFstatic()* and
kinetic friction *setSurfaceFdynamic()*.

There are also functions in the base class for setting the force field
parameters; they set the approximation point *setFF\_Origin()*, the
force at that point *setFF\_Force()*, the jacobian of the force field
*setFF\_Jacobian()* and the bounding radius *setFF\_Radius()*.
