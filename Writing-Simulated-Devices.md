To be able to connect a simulated instrument to a bus, a specific instrument class for the instrument model must be written. However, once this is done, an unlimited number of copies of instruments of that model can be connected to different buses.


Based on the connection type (Serial vs GPIB) either the SimulatedSerialInstrumentInterface or SimulatedGPIBInstrumentInterface must be subclassed to make a generic instrument class. Generic instrument classes represent a type of instrument (such as an oscilloscope). 




# Writing a Generic Instrument Class
1. Look at the interface for the type of device one is writing (SimulatedGPIBDeviceInterface or SimulatedSerialDeviceInterface). Some properties of the interface already have values and some functions are already written. This interface should be copied into the generic class as is (to help those who will subclass this generic device in the future), except that the _set_default_settings_ function must be extended. 

2. _set_default_settings_ is used to initialize object variables with starting values. Object variables the user initializes here represent properties that will change based on commands sent to the device and they collectively represent its state.  set_default_settings will automatically be called when a device is added and, in the GPIB case, when the universal reset command “*RST?” is sent to it. Some default values will be the same across all models of instruments of that type, and these can just be hardcoded in.  However, the default values for some properties are specific to device models- these should be written as class variables set to None and the properties should be set to these variables in set_default_settings. Valid ranges for properties should also be written as class variables set to None (as should any other property whose value is specific to a device model and will never change when commands are sent to the device). 

3. Subclass OutputSignal if applicable, and in doing so extend _initialize_signal_properties_ and implement _calculate_signal_. _initialize_signal_properties_ will be used to allow users to define object variables of their OutputSignal subclass representing signal properties, which can be set to new values in Serial/GPIB command-handling functions in the generic device class. In _initialize_signal_properties_,these can either be initialized to hardcoded values, or None if they are specific to instrument models. _calculate_signal_ will be used to create an output signal function from the current values of the signal properties. To give object properties to the OutputSignal, use a format where for each signal property, say ‘exampleproperty’, the OutputSignal has an object variable called exampleproperty_val and two property-decorated functions, an “exampleproperty getter” and an “exampleproperty setter”. The getter returns the value of exampleproperty_val, and the setter sets exampleproperty_val but also calls update_signal right after. Then, when a generic device method sets a signal property of a channel to a new value, its SignalLog willautomatically be updated with the new signal- simulating the signal going across the simulated cable changing! Also, specify what object type the channels list should be filled with during instantiation by assigning the OutputSignal type as a value to class property signal_type. As an example of an OutputSignal subclass, see SimulatedPiezoSignal.

4. Extend a new SimulatedSerialInstrumentInterface (or SimulatedGPIBInstrumentInterface) function in the generic device class called set_signal_properties_starting_values.  set_signal_properties_starting_values will automatically be applied to each channel in channels when the simulated device’s set_default_settings method is called. set_signal_properties_starting_values automatically calls each channel’s initialize_signal_properties before applying the new logic added by the generic-device-writer when extending (which should initialize the properties that were set to None in initialize_signal_properties), to give each OutputSignal starting values for properties (or values to reset to if GPIB command *RST is sent)



5. Write the different functions to handle all the valid commands one thinks will be sent to the device during an experiment, using these class and object variables (however, if one simply wants the device to do nothing when receiving some command and not throw an error, no handler needs to be written for that command), or properties of channels. Inside the body of the function, one should start by checking that the type of each argument is as expected (as all arguments will be passed to the functions as strings), and that each argument is within the required range. Fortunately, all the user must do is call a provided helper function _enforce_type_and_range_ to do so, giving the function the expected type and legal range.

6. Although many types of errors are covered in the SimulatedInstrumentError class’ internal dictionary, device classes may have their own specific types of errors that users may want to write. All one must do in this case is create a class extending SimulatedInstrumentError and give it just one class property called _user_defined_errors_. This property must be a dictionary in the same format as the base SimulatedInstrumentError’s error dictionary, and each key-value entry will simply be added to the base class’ error dictionary (so keys should not conflict). Then, this more specific error type should be raised in the generic device’s functions.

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