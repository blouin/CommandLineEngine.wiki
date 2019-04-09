# Configuring command parameters
A command is usually executed with parameters, which map to the parameters of the functions.
Since parameters can have default values, command parameters are printed in help as **parameters** when required and **options** when optional (or having default values). represents an executable unit of work that can be executed by your tool.  

## The `Parameter` attribute
All method parameters are automatically mapped to either parameters or options depending on if a default value is specified in the code.
Hoever, it is possible to decorate a function parameter the `Parameter` attribute, located in the `CommandLineEngine.Attributes` namespace. 
This attribute accepts the following values, all of which are optional:

Property | Use
------------ | -------------
Name | Allows you to override the name of the parameter, by default, uses the parameter name. Passed as `--name value`.
ShortName | Allows you to specify a a short name for the parameter. Passed as `-shortName value`.
Description | Allows you to specify a description for the parameter, will be shown in help.

> A command will be executable using `MyApp.exe commandName --name nameValue -shortName shortNameValue`

## The `ParameterHidden` attribute
Parameters can be hidden from help generated on execution. The parameter you wish to hide from help simply needs to be decorated with the `ParameterHidden` attribute, located in the `CommandLineEngine.Attributes` namespace. 
This attribute has not additional properties
> This can be useful for debug purposes. Hidden parameters will still be read and passed to the command during execution.