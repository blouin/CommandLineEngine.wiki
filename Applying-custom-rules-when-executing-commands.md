You may include custom rules / logic when parsing command line arguments. 
For instance, you may have a parameter only required in case another has a specific value.
For this, you need to write the rule in code.

<br />

### The `ParameterRule` attribute
Derive a class from `ParameterRuleAttribute`, located in the `CommandLineEngine.Attributes` namespace, in order to create a rule in your language of choice. 
Then decorate the method parameter you wish to apply the rule. The rule will be evaluated when your command is executed.

<br />

Example:
```c#
public sealed class ParameterRuleTest : CommandLineEngine.Attributes.ParameterRuleAttribute
{
    public override bool Evaluate(InputArguments inputArguments, OperationResult operationResult)
    {
        return true;
    }
}

[CommandLineEngine.Attributes.Command()]
static int SingleCommand([ParameterRuleTest] string parameter) 
{

}
``