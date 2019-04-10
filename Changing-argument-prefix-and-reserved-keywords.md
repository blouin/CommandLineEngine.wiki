You can customize you application by changing the argument prefixes and reserved keywords.

<br />

## Using `Parser.Configuration` for prefixes
The prefixes can be changed by using the `LongParameterPrefix` and `ShortParameterPrefix` properties on `Action<Parser.Configuration> configurationBuilder`.
Both properties are of type `string`.

> By default, long parameters are passed using `--` and short parameters are passed using `-`.

<br />

## Using `Parser.Configuration` for reserved keywords
The reserved keywords can be changed by using the `LongParameterPrefix` and `ShortParameterPrefix` properties on `Action<Parser.Configuration> configurationBuilder`.
This property is a `string[]`.

> These keywords, when specified by a user calling your program, will print help.

<br />

### Sample

```c#
static void Main(string[] args)
{
	CommandLineEngine.CommandExecutor.Execute(args, configurationBuilder: c =>
	{
		c.LongParameterPrefix = "--";
		c.ShortParameterPrefix = "-";
		c.HelpCommandNames = new[] { "--help", "-h", "?" };
	}
}
```