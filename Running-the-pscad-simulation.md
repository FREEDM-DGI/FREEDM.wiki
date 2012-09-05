This tutorial describes how to configure a PSCAD simulation to communicate with the simulation server.
It assumes that the simulation already has the _pscad\_send_ and _pscad\_recv_ components, and that
these components have already been configured to send and receive data signals.

# Download the Simulation

1. Download the simulation from [github](https://github.com/scj7t4/FREEDM/downloads).
2. Extract the _.psc_ file and the _psocket.c_ file to a new directory dedicated to the simulation.  The _.psc_ file contains the PSCAD simulation, which relies on the _psocket.c_ file to run.
3. Move the provided _.xml_ file to the `PSCAD-Interface/config/` folder of the machine running the simulation server.  This file has been configured to work with the provided simulation.

# Configure the PSCAD Simulation

1. Open the _.psc_ file.  This will require a machine that runs PSCAD and a PSCAD Educational license.
2. Locate the _send_ component shown below.
<br>![send_component](http://i.imgur.com/o0auq.png)<br>
3. Double-click on the box labeled _pscad\_send_ to access its properties.
<br>![send_properties](http://i.imgur.com/JBnAX.png)<br>
4. In the example, the component has been configured to connect to a simulation server located at 131.151.89.229:8000.  The IP address and port number fields should be modified to connect to the machine that will run the simulation server.  Note that the default values should not be used to prevent contention with other simulations run by the FREEDM-DGI team.
5. Locate the _recv_ component below and configure it in the same manner.
<br>![recv_component](http://i.imgur.com/cFghc.png)<br>