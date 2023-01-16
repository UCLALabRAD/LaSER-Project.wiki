To be able to connect a simulated instrument to a bus, a specific instrument class for the instrument model must be written. However, once this is done, an unlimited number of copies of instruments of that model can be connected to different buses.


Based on the connection type (Serial vs GPIB) either the SimulatedSerialInstrumentInterface or SimulatedGPIBInstrumentInterface must be subclassed to make a generic instrument class. Generic instrument classes represent a type of instrument (such as an oscilloscope). 




# Writing a Generic Instrument Class
1. Look at the interface for the type of device one is writing (SimulatedGPIBDeviceInterface or SimulatedSerialDeviceInterface). Some properties of the interface already have values and some functions are already written. This interface should be copied into the generic class as is (to help those who will subclass this generic device in the future), except that the _set_default_settings_ function must be extended. 
2. _set_default_settings_ is used to initialize object variables with starting values. Object variables the user initializes here represent properties that will change based on commands sent to the device and they collectively represent its state.  set_default_settings will automatically be called when a device is added and, in the GPIB case, when the universal reset command “*RST?” is sent to it. Some default values will be the same across all models of instruments of that type, and these can just be hardcoded in. 

2. However, the default values for some properties are specific to device models- these should be written as class variables set to None and the properties should be set to these variables in set_default_settings. Valid ranges for properties should also be written as class variables set to None (as should any other property whose value is specific to a device model and will never change when commands are sent to the device). 
3. Subclass OutputSignal, and in doing so extend initialize_signal_properties and implement calculate_signal

3. The next step is to write the different functions to handle all the valid commands one thinks will be sent to the device during an experiment, using these class and object variables (however, if one simply wants the device to do nothing when receiving some command and not throw an error, no handler needs to be written for that command). Inside the body of the function, one should start by checking that the type of each argument is as expected (as all arguments will be passed to the functions as strings), and that each argument is within the required range. Fortunately, all the user must do is call a provided helper function _enforce_type_and_range_ to do so, giving the function the expected type and legal range. 

4. Although many types of errors are covered in the SimulatedInstrumentError class’ internal dictionary, device classes may have their own specific types of errors that users may want to write. All one must do in this case is create a class extending SimulatedInstrumentError and give it just one class property called _user_defined_errors_. This property must be a dictionary in the same format as the base SimulatedInstrumentError’s error dictionary, and each key-value entry will simply be added to the base class’ error dictionary (so keys should not conflict). Then, this more specific error type should be raised in the generic device’s functions.



# Writing a Specific Instrument Class
1. Create a new model-specific class, subclassing the generic instrument class representing the instrument's type.
2. Look at the class variables for the base class, other than the command_dict. Any that have a value of None need to be filled in with constant values specific to the device model, which can be found in the Programmer’s Manual or User Manual. These are typically necessary ranges and default values for device properties, so they need to be filled in. The exceptions are the serial communication parameters the device requires if it's a serial device, such as required_baudrate: users may leave these as None to indicate the device is indifferent to the value of that parameter. 
3. Any functions and properties that have a value other than None can be overridden, but they are the recommended implementations / values based on the connection type. For example, for the serial devices, one of these is process_communication_parameters which defines how the device reacts to an incorrect communication parameter- the default behavior is to give an error if any parameter it cares about has an incorrect value, but the specific-device-writer may want to change this. 
4. Next, the user must write the command_dict for their device. This is done by writing a Python dictionary where the keys are two-tuples. The first element of each such key is a valid command header in the serial case, or a SCPI command header structure in the GPIB case (which can each be found in the instrument model’s Programmer’s Manual), and the second element is an integer or a list of integers specifying the different numbers of arguments that command can have. The value a key maps to is the function from the generic device base class that the user wants to handle the command. If the user just wants to mark a command as a valid command so an error is not raised, but doesn't want the device to actually do anything, they set the value the key maps to to None.

5. Go to the HSS config file and add a 2-tuple to the sim_instr_models list of form (module class is located in relative to UCLA_CS_labrad package, name of specific instrument class)





Of course, there may be in-between cases where there’s already a generic class for the device but it doesn’t have all the pre-written functionality the user desires. In this case the specific-device-writer should extend the set_default_settings method to initialize any new object properties, and then override functions from the base class or write new ones to get the desired functionality before writing the command dict.

# Simulated Instrument Library
Piezo Boxes
> AMO3

Function Generators
> Agilent33210A

Oscilloscopes
> Keysight DSOX2024A