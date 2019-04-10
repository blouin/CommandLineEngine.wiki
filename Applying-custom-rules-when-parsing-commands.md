You may include custom rules / logic when parsing arguments. 
For instance, you may have a parameter only required in case another has a specific value.
For this, you need to write the rule in code.

<br />

### The `ParameterRule` attribute
Derive a class from `ParameterRuleAttribute`, located in the `CommandLineEngine.Attributes` namespace, in order to create a rule in your language of choice. 
Then decorate the method parameter you wish to apply the rule.

<br />

Example:
```c#
public sealed class ParameterRuleTest : CommandLineEngine.Attributes.ParameterRuleAttribute
{
    public override bool Evaluate(InputArguments inputArguments, OperationResult operationResult)
    {
        operationResult.Messages.Add(new Warning("FYI: a custom rule running..."));
        return true;
    }
}

[CommandLineEngine.Attributes.Command()]
static int SingleCommand([ParameterRuleTest] string parameter) 
{

}
``