The library allows the user to create intelligent CBUS modules with full functionalities without worrying with the CBUS protocol.
The library offers the following features:
* automatic handle of the cbus messages.
* learn the events in automatic form
* supports both flim and slim mode. in slim mode the node number has to be hardcoded or an extra hardware added to the arduino board to set it.
* handles the accessory messages, config messages and general messages. dcc messages not implemented. 
* saves the parameters in the eprom automatically.
* matches automatically the incoming events with the learned events.
* support the MERG boads leds (yellow and green)
* support the MERG push button to toggle between FLIM and SLIM
* full compatibility with FCU
* allow the user define the amount of node variables and the number of learned events. limited by the arduino board memory.
* automatic handle of DCC messages. one would use this if building a CAB or drive locos automatically.

What is not supported:

* automatic software upload