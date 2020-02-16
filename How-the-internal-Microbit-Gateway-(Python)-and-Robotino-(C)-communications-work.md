This wiki page will provide a quick summary of how the communications between the internal Festo's Microbit Gateway and Robotino communicates from Python to C code.


***

![Festo Components](https://i.imgur.com/6lUMCCx.png)

### Microbit 1 (MakeCode Microbit)
This is the Microbit controller that the MakeCode user can flash their script to, in order to send instructions to interact with the Festo. In the context of this wiki page, this is the irrelevant microcontroller but how it communicates with the Festo components (Microbit 2 and Robotino) is through the usage of radio.

### Microbit 2 (Microbit Gateway)
This is the Microbit controller inside the Festo, connected via USB to the Robotino. Inside, it contains the [Microbit Gateway Code](https://github.com/WIT-BinBot-2020/pxt-binbot-wit-2020/blob/dev/microbit_gateway_python/microbit.py) which currently just ensures that the incoming radio message is a valid message from a MakeCode Microbit, retrieves the intended transmitted message and sends it to the Robotino via the COM port. It also attempts to wait for any message sent back by the Robotino.

### Robotino (Linux Machine)
This is the main Linux Machine that performs the BinBot movement and/or sensor data request. It contains a number of built-in Festo code to activate its associated motors and sensors, and also the master [BinBot.c](https://github.com/WIT-BinBot-2020/pxt-binbot-wit-2020/blob/dev/robotino_c/binbot.c) code to continuously process instructions sent by the Microbit Gateway. It detects for any data to the COM port from the Microbit Gateway and streams it. It sends data back by writing to the COM port directory.