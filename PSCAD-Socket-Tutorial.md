This tutorial covers how to send and receive new data inside of the PSCAD
simulation.  It assumes the simulation has already been configured to use
sockets.

# Sending Data
This section describes how to use the _pscad\_send_ component to send a new
signal to the simulation server.  The _send_ component, as it shall henceforth
be called, can be found on the main simulation page and should resemble:

![send_component](http://i.imgur.com/o0auq.png)

Older versions of the simulation do not have the _array merge_ component seen
in this image.  This component is not required if the simulation sends less
than 12 signals.  If the simulation does not have an _array merge_, skip the
steps that mention it in the tutorial.

1. Locate a _data merge_ component with less than 12 attached signals.  If all
of the components already have 12 signals, skip to the bottom of this section.
An example of a _data merge_ is shown below.  
![data_merge](http://i.imgur.com/8M3FB.png)
2. Double click the _data merge_ component to access its properties.
3. Change `Number of input taps` to be one larger than the current value.
4. Attach the new signal to the new line that appears from the _data merge_.
5. Check that the _data merge_ component is still connected to its output wire.
6. Double click on the _array merge_ component to access its properties.  
![array_merge](http://i.imgur.com/cbFmS.png)
7. Change `Number of Inputs (Total)` to be one larger than the current value.
8. For the input port associated with the _data merge_ modified by the previous
steps, increase `Number of Inputs (Port #)` by 1.  Each input port is labeled
`input1` through `input5` on the main schematic.  If the new signal was added
to the _data merge_ connected to `input1`, then `Number of Inputs (Port 1)`
must be incremented.
9. Double click on the _send_ component to access its properties.  
![send_properties](http://i.imgur.com/JBnAX.png)
10. Change `Number of Inputs` to be one larger than the current value.

If all of the _data merge_ components have 12 attached signals:

1. Double click on the _array merge_ component to access its properties.
2. Change `Number of Input Ports` to one higher than its current value.
3. Set `Number of Inputs (Port #)` for the newly enabled input port to 1.
4. Change `Number of Inputs (Total)` to one higher than its current value.
5. Attach the new signal to the new line that appears from the _array merge_.
6. Double click on the _send_ component to access its properties.
7. Change `Number of Inputs` to be one larger than the current value.

Note that the signal should be replaced with a _data merge_ if more than one
new signal are being merged together.

# Receiving Data
This section describes how to use the _pscad\_recv_ component to receive new
data from the simulation server.  The _recv_ component, as it shall henceforth
be called, can be found on the main simulation page and should resemble:

![recv_component](http://i.imgur.com/cFghc.png)

Older versions of the simulation do not have the _array merge_ component seen
in this image.  This component is not required if the simulation receives less
than 12 signals.  If the simulation does not have an _array merge_, skip the
steps that mention it in the tutorial.

1. Locate the set of _data tap_ components attached to the output of the _recv_
component.  An example of a _data tap_ is shown below.  
![data_tap](http://i.imgur.com/x314N.png)
2. Copy a _data tap_ and attach it to the same output wire.
3. Double click on the new _data tap_ to access its properties.
4. Set `Start at Index Number` to be one greater than the largest _data tap_.
5. Attach the new signal to the new _data tap_ component.
6. Double click on the _recv_ component to access its properties.  
![recv_properties](http://i.imgur.com/4wq7w.png)
7. Change `Number of Outputs` to be one higher than its current value.
8. Create a new constant to use for the initial value of the new signal.
9. Follow steps 1 through 8 of the *Sending Data* tutorial on the _data merge_
attached to the _recv_ component.  Treat the constant as the signal mentioned
in these steps.