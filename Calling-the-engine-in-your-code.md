You can use the two classes in the root `CommandLineEngine` namespace to interact with your code once configured.

<br />

## The `CommandExecutor`
This class contains a single method, `Execute()`, whose main propose is to execute.
This method *should* be called from the `Main` method, by passing the recieved arguments.

Many overloads exists, but the full list of parameters is:

Name | Use
------------ | -------------
string[] args | Required. Arguments recieved from command line.
Type[] types | Type in which to extract commands. Can be null to scan entire assembly, a single type, or a list of types. Can also be in external assembly.
IHelpFormatter helpFormatter | Formatter to use when displaying help. By default, to a console. See [[creating custom help output|Creating-custom-help-output]].
Action<Parser.Configuration> configurationBuilder | Action to configure the engine. See [[changing the application name|Changing-the-application-name]] and [[changing argument prefix|Changing-argument-prefix]].

> If you pass `null` as arguments, they will be gathered from the `Environment` class.

<br />

## The `CommandParser`
This class contains methods to Parse() the commands and parameters and PrintHelp().

> This class should not be called directly, mostly used by `CommandExecutor` and for debugging purposes.
