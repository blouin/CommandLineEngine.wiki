# Defining a default command
One command can optionally be set as the default command, so that it does not need to be specified by the user at run-time. 
> Defining a default command is not required in case you define a single command in your code. The engine will automatically known to execute.

## The `CommandDefault` attribute
The command you wish to define as the default simply needs to be decorated with the `CommandDefault` attribute, located in the `CommandLineEngine.Attributes` namespace. 
This attribute has not additional properties
> A single command can be defined as the default.