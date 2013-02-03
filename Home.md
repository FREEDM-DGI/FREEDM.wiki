Welcome to the FREEDM Wiki!

Developers outside of Missouri S&T are encouraged to use the stable [release branch](https://github.com/scj7t4/FREEDM/tree/release), rather than master. The master branch is our unstable development branch and contains experimental, unsupported code.

## FREEDM 1.2 User Guide
* [[FREEDM Configuration]] Tutorial for the current release
* [[Setting up PSCAD]] Details how to use the PSCAD Driver
* [[Run with RTDS]] Explains how to run FREEDM code using the RTDS simulation

## In Development
* [[FREEDM 1.3 Configuration (WIP)]] Tutorial for the next release
* [[Configuring Timings]] Tips on how to adjust the real time parameters
* [[Keeping it Real Time]] Shows how the real time scheduler could work.
* [[Timer Settings in the Real Time Code]] A note about the use of timers. 
* [[ReadHandler Changes]] Documents the changes to the module ReadHandlers pushed on 7-25-2012
* [[Reading Group State From CDeviceLogger]] Allows accessing the group status via a device.

## Using Git
* [[Using Git for Fun and Profit]] Gets you started with git
* [[A General Git Work Flow]] A workflow that will cause very few heart-aches.
* [Git Workflow Presentation](https://docs.google.com/presentation/d/1xkzZtB6TdljOmJN1C4SgU_VMdfKsSfza6E8jPOZHJsQ/edit) Stephen's presentation showing a good Git workflow.
* [Git Pull Requests Presentation](https://docs.google.com/presentation/d/1VDBac6PDuUK6Ivcz5Te1RGgDI6mPP64R7qexaCAb4rE/edit) Another git presentation, this one is on how to use the pull request system.

## Compiling FREEDM
* [[CMake Tutorial]] A guide to the compilation and configuration of the FREEDM DGI.
* [[Faster Compilation of FREEDM]] How to increase your compilation speed by 63%.

## Device and Adapter Tutorials
These pages document the latest device/adapter changes in the master branch. _This documentation does not apply to FREEDM v1.2._
* [[Writing the Adapter Specification]] explains how to configure adapters and their devices.
* [[Using the Device Manager]] explains to access and manipulate devices.
* [[Creating a Device Type]] explains how to create a new device type.
* [[Creating an Adapter]] explains how to create a new adapter.

These pages document the PlugNPlay sidebranch. These changes are not yet in master.

* [[Plug and Play Configuration]] explains how to configure plug and play devices.
* [[Plug and Play TCP Protocol]] explains the packet format used by plug and play devices.

## Simulation Tutorials
* [[Configuring the Simulation Server]] explains how to configure the adapters.
* [[Running the PSCAD Simulation]] explains how to download and configure the simulation.
* [[Simulation Server Overview]] explains how to configure and extend the simulation server.
* [[Using Sockets in PSCAD]] explains how to send and receive data in PSCAD using TCP sockets.

## Design Documentation & Tutorials
* [[FREEDM Cluster II: The-Wrath of Kahn]] Stuff about the cluster
* [[Shared PeerNode Structure]] tells about the base peernode structure used by group management.
* [[Configuring FREEDM]] explains how to configure DGI over multiple computers
* [[Using Fabric]] explains how to use Python's Fabric to launch DGI networks quickly
* [[Code Formatting with Astyle]] explains how to use astyle to reformat your old code
* [[State Collection Interface Documentation]] explains how state collection works in DGI
* [[Group Management Interface Documentation]] explains how modules can query group management instances for their current state.
* [[Cross Compile Guide For TS 7800]] Explains how to cross compile FREEDM for a TS-7800.

## Old Docs
* [[FREEDM Configuration (1.0)]] This is the only tutorial to use for installation of FREEDM v1.0