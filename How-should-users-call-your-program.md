When the code is executed by the user, the first argument is the command name, followed by the arguments. 
The library will find the command and execute it passing in the parameters recieved. 
Otherwise, it will print help information.

<br /><br />

Assuming the code compiles to MyApp.exe, a sample command would be
```
MyApp.exe SayHello --name UserName
or
MyApp.exe SayHello -n UserName
```

> Command name can be ommited if (a) there is a single command or (b) there is a default command

<br />

### General idea of logic
1. The list of commands and parameters are parsed from the code.
1. The command to run is extracted.
1. The other arguments are extracted.
1. Command method is invoked.