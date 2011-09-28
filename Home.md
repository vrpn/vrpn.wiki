Virtual Reality Peripheral Network - unofficial repo
A cross-platform set of libraries and applications permitting use of a wide variety of VR-related device.

The upstream repository information can be found here: <http://vrpn.org> - in particular, gitweb is here: <https://cvs.cs.unc.edu/git/?p=vrpn.git>

*The "master" branch is not the latest upstream branch* - rather, it contains what I consider *my personal most "up-to-date" useful stable VRPN*: it's generally the latest upstream with stable statuses of my other branches merged into it.

Other branch descriptions:

- cleanup-cmake: exactly what it sounds like: the branch where I work on improvements to the CMake-based build system.
- debian: A packaging branch for ubuntu jaunty for git-buildpackage and/or debuild: note that it should be used with the "upstream" branch, not the "master" branch. Only good for 07.22 right now, due to lack of attention. (The ubuntu/ branches are simply the ports of this packaging to other distro releases.)

The URL listed is the official project web site, and is the source of only the "upstream" branch in this repository.