### LaSER-Project Wiki

Welcome to the wiki for LaSER-Project. The brilliant minds at UCLA Physics' Hudson and Cambpell Labs use [LabRAD](https://github.com/labrad)  as their platform of choice for experimental control. Generally speaking, LabRAD provides a platform to allow one to easily break complex software into smaller, simpler modules that can communicate with each other over a network using a server/client protocol based on procedure-calling.

[pylabrad](https://github.com/labrad/pylabrad) is a package designed to provide a Python wrapper over the core LabRAD system, which was written in Scala. EGGS-Campbell, the experimental control software repository used by both the Hudson and Campbell labs, is built on top of pylabrad and implements several servers related to scheduling and running experiments, which not only write commands to various instruments, but also measure and record the data they acquire.

The goal of this project is to give these labs the ability to simulate various instruments used in these experiments as desired, by writing the internal logic of each instrument as a Python class . Simulation takes place at a level low enough to fine-tune how an instrument should respond to any specific command with the power of any Python library at one's disposal, but at a high enough level that one gets to write in Python and also does not have to concern themselves with how bytes get to the device and leave it. When writing a device, all one must do is specify a mapping of command strings to handler functions, and add attributes specific to the device (to maintain some sort of state) that the command handlers will save values to, or get values from.

There are two main servers in the EGGS-Campbell repository that communicate with hardware directly, the SerialBusServer (for Serial devices) and the GPIBBusServer (for GPIB devices). Simulation logic is added to these servers with care using a "real boy" philosophy.  Of course, at a minimum it's essential that when clients (usually other servers) interact with these servers, the sequence of procedure calls is exactly the same whether the device is real or simulated. One procedure call is required to mimic physically plugging in a device to a bus; there's no getting around this. However, after this, every procedure call made is exactly the same whether one is communicating with a simulated or physical device. seek to make logic specific to simulation is as limited as possible and nonexistent by the time one has a Python object representing a connection to an instrument in hand. This care and respect for the fact that most of the time, the simulation feature will not be used.Those who find themselves browsing the repository code will note that most logic surrounding simulation is packed within one module, the HardwareSimulationServer. Of course, other servers must communicate with this server in order to communicate with simulated devices, but this logic strictly takes place in methods that poll for devices, methods that handle signals from the HardwareSimulatedServer about the current array of available simulated devices**. Once the instrument object (PySerial for Serial Devices and has 

. Particular use cases within

** For Serial Devices only, there's also a method that initializes a python object representing the device that has some logic specific to simulated devices. This is fortunately not necessary in the GPIB case because the logic takes place at a lower level, in a [pyvisa backend](https://pyvisa.readthedocs.io/en/1.12.0/advanced/backends.html) that wraps the NI-VISA driver c code in python (much like the default pyvisa backend) while also providing simulation logic based on the address of the instrument one opens a connection to.








