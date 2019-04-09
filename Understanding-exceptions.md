# Understanding exceptions
Exceptions thrown by the library fall into one of the two following categories: **parse exceptions** and **execution exception**.
Both exceptions will provide detail about the error by checking the `OperationMessages` so you debug the error.

## Parsing error: the `CommandLineEngineDevelopperException`
This exception is thrown when the configuration of available commands is invalid. 
These errors do not depend on the arguments recieved, simply based on discovery of available commands and parameters.
They require code changes by the developper before being valid.

When loading the code, the library performs the following check, and will raise an error in invalid check:
1. Ensure there is at least one command.
1. Ensure there is at most one default command.
1. Ensure no command name have spaces in them.
1. Ensure no command are reserved keywords (by default: ``--help`, `-h`, `?`).
1. Ensure all commands have distinct names.
1. Ensure all custom validation rules are valid. See [[Applying custom rules when parsing commands|Applying-custom-rules-when-parsing-commands]]
1. Evaluate command parameters.
   1. Ensure all parameters have distinct names.
   1. Ensure no parameters have spaces space in them.
   1. Ensure no parameters are reserved keywords (by default: `--help`, `-h`, `?`).

## Execution error: the `CommandLineEngineDevelopperException`
This exception is thrown when validating input arguments (from user) and executing commands.
Most cases of invalid arguments will simply print the help on how to use your API, but some cases can throw errors.

1. Invalid type is recived (argument is converted from `string` on command line to the type specified in the method).
1. Can not find a public non-empty constructor (in case command is not static).

> In order to avoid some of these issues, I recommand leaving method parameters as string and performing the cast yourself.