Welcome to the FREEDM DGI wiki! Documentation for users outside of Missouri S&T comes first; documentation for devs at Missouri S&T follows.

[Download the latest FREEDM DGI (Release 1.6.3)](https://github.com/scj7t4/FREEDM/archive/1.6.3.tar.gz)

# User Documentation

## General Configuration

* [[New Features in FREEDM 1.6]] Cool new stuff in this release
* [[FREEDM 1.6 Configuration]] How to install and configure the FREEDM simulation
* [[Statically Configuring Hostnames for FREEDM]] You can't form groups without consistent hostnames
* [[Writing the RTDS Adapter Specification]] How to configure adapters and their devices
* [[Multiple DGI per Host]] How to run multiple DGI on a single host
* [[Generating Stack Traces]] How to get a stack trace if the DGI crashes
* [[Interaction With Physical Topology]] Describes the physical topology module.

## PSCAD Tutorials

* [[Running the PSCAD Simulation]] How to download and configure the simulation
* [[Configuring the Simulation Server]] How to configure device adapters
* [[Using Sockets in PSCAD]] How to send and receive data in PSCAD using TCP sockets

## Supplemental Documentation

* [[Cross Compile Guide for TS-7800]] How to cross compile FREEDM for a TS-7800
* [[TS-7800 USB Wi-fi Adapter Installation]] USB Wi-fi driver installation guide for a TS-7800
* [[Configuring Timings]] Tips on how to adjust the real time parameters
* [[Reading Group State From CDeviceLogger]] Allows accessing the group status via a device
* [[Using The Logger: Utilizing the DGI's Cloud Archiver]] Information on getting the information

# Developer Documentation

## Getting Started

* [[CMake Tutorial]] Compilation and configuration of the FREEDM DGI
* [[FREEDM Cluster II: The-Wrath of Kahn]] Stuff about the cluster
* [[Using Fabric]] How to use Python's Fabric to launch DGI networks quickly
* [[Code Formatting with Astyle]] How to use astyle to reformat your old code

## Git
* [[Using Git for Fun and Profit]] Gets you started with Git
* [[A General Git Work Flow]] A workflow that will cause very few heart-aches
* [Git Workflow Presentation](https://docs.google.com/presentation/d/1xkzZtB6TdljOmJN1C4SgU_VMdfKsSfza6E8jPOZHJsQ/edit) Stephen's presentation showing a good Git workflow
* [Git Pull Requests Presentation](https://docs.google.com/presentation/d/1VDBac6PDuUK6Ivcz5Te1RGgDI6mPP64R7qexaCAb4rE/edit) Another Git presentation; this one is on how to use the pull request system

## DGI Design

* [[Keeping it Real Time]] How the real time scheduler works
* [[Module Quickstart]] How to create modules
* [[State Collection Interface Documentation]] How state collection works in DGI
* [[State Collection Interface Documentation for Multiple Devices]] How state collection works with multiple devices
* [[State Collection API Updates with Google Protocol Buffers]] Updates state collection docs with Google Protocol Buffers implementations.
* [[Group Management Interface Documentation]] How modules can query group management instances for their current state
* [[Simulation Server Overview]] How to configure and extend the simulation server
* [[Cyber Physical Invariant Integration Test Documentation]] How to set up basic test scenario for using cyber and physical invariant to guard power migration

## About the Code

* [[Timer Settings in the Real Time Code]] A note about the use of timers
* [[Shared PeerNode Structure]] Tells about the base peernode structure used by group management
* [[ReadHandler Changes]] Documents the changes to the module ReadHandlers pushed on 7-25-2012

## Device and Adapter Tutorials

* [[Using the Device Manager]] How to access and manipulate devices
* [[Creating a Device Type]] How to create a new device type
* [[Creating an Adapter]] How to create a new adapter
* [[Plug and Play Configuration]] explains how to configure plug and play devices
* [[Plug and Play TCP Protocol]] explains the packet format used by plug and play devices