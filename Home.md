Welcome to the FREEDM DGI wiki! Documentation for users outside of Missouri S&T comes first; documentation for devs at Missouri S&T follows.

# User Documentation

## General Configuration

* [[FREEDM 1.3 Configuration]] How to install and configure the FREEDM simulation
* [[Writing the Adapter Specification]] How to configure adapters and their devices
* [[Run with RTDS]] How to use the RTDS driver

## PSCAD Tutorials

* [[Running the PSCAD Simulation]] explains how to download and configure the simulation.
* [[Setting up PSCAD]] How to use the PSCAD driver
* [[Configuring the Simulation Server]] explains how to configure the adapters.
* [[Using Sockets in PSCAD]] explains how to send and receive data in PSCAD using TCP sockets.

## Supplemental Documentation

* [[Cross Compile Guide For TS-7800]] Explains how to cross compile FREEDM for a TS-7800.
* [[Configuring Timings]] Tips on how to adjust the real time parameters
* [[Reading Group State From CDeviceLogger]] Allows accessing the group status via a device.

# Developer Documentation

## Using Git
* [[Using Git for Fun and Profit]] Gets you started with git
* [[A General Git Work Flow]] A workflow that will cause very few heart-aches.
* [Git Workflow Presentation](https://docs.google.com/presentation/d/1xkzZtB6TdljOmJN1C4SgU_VMdfKsSfza6E8jPOZHJsQ/edit) Stephen's presentation showing a good Git workflow.
* [Git Pull Requests Presentation](https://docs.google.com/presentation/d/1VDBac6PDuUK6Ivcz5Te1RGgDI6mPP64R7qexaCAb4rE/edit) Another git presentation, this one is on how to use the pull request system.

## Device and Adapter Tutorials

### Master Branch

* [[Using the Device Manager]] explains to access and manipulate devices.
* [[Creating a Device Type]] explains how to create a new device type.
* [[Creating an Adapter]] explains how to create a new adapter.

### Plug and Play Branch

* [[Plug and Play Configuration]] explains how to configure plug and play devices.
* [[Plug and Play TCP Protocol]] explains the packet format used by plug and play devices.

## Miscellaneous Documentation

* [[CMake Tutorial]] A guide to the compilation and configuration of the FREEDM DGI.
* [[FREEDM Cluster II: The-Wrath of Kahn]] Stuff about the cluster
* [[Using Fabric]] explains how to use Python's Fabric to launch DGI networks quickly
* [[Code Formatting with Astyle]] explains how to use astyle to reformat your old code

## Design Documentation

* [[State Collection Interface Documentation]] explains how state collection works in DGI
* [[Group Management Interface Documentation]] explains how modules can query group management instances for their current state.
* [[Simulation Server Overview]] explains how to configure and extend the simulation server.
* [[Shared PeerNode Structure]] tells about the base peernode structure used by group management.
* [[Keeping it Real Time]] Shows how the real time scheduler could work.
* [[Timer Settings in the Real Time Code]] A note about the use of timers. 
* [[ReadHandler Changes]] Documents the changes to the module ReadHandlers pushed on 7-25-2012