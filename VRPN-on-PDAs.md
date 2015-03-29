# Compiling and using VRPN on PDAs

## Android-based PDAs

An android application running a VRPN server is in the vrpn_android directory in the main source-code tree; thanks to Eric Boren, Duncan Lewis, Ted Driggs, and Kristen Janick from UNC's Comp 523 class for writing this. (Evan Suma reports that as of September 2012 this version no longer compiles right out of the box, presumably due to changes in the Android build platform since it was developed.) This was used as the basis for a native Java port of the VRPN server by Alexander Mosow, who placed the resulting code at https://github.com/worosom/java_vrpn.

Philippe Crassous added Android support that uses a JSON interface (which he also wrote) to talk with VPRN. It can be found in the android_widgets subdirectory in the main source tree.

Evan Suma has an Eclipse project that uses the Android NDK to compile VRPN client files. He reports: You can find the Android make files and the VRPN source code (which I had to hack quite a bit to fix compile errors for the Android platform) in the "jni" subfolder. The compiled binary is in the "libs\armeabi" folder. The files themselves were shared on SugarSync at https://www.sugarsync.com/pf/D6088361_66843887_6757566.

Andrew Montag provided instructions and patches for how to build a client-side library for the Android. These instructions are in java_vrpn/README_Android.txt. His patches have since been pulled into the main source tree.
