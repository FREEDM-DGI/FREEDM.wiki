## System Requirements

In order to use the DGI software, you must have n computers (where n is the number of DGI instances you want to run) each with the following:

* GCC compiler
* Boost 1.46 or Greater

The lineclient and PSCAD software requires:

* GCC Compiler
* Boost 1.46 or Greater
* PSCAD Professional 4X

The launching utility which spawns a line client and the DGI instances requires a machine that has:

* Python 2.7
* Fabric 1.3.1 or greater
* SSH access to all involved machines

## Compiling Boost / Installing Boost

FREEDM has been compiled with Boost 1.46 and greater (including the new release 1.48) and is expected to work with those versions. We recommend installing the boost development packages for your system and using those, however, if you run into issues with that, we have always had success building them from source. The boost website provides a detailed guide on how to do this in the [http://www.boost.org/doc/libs/1_48_0/more/getting_started/](Boost Getting Started Guide)

