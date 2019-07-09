The `ValidatingViewModel` abstract class provides an implementation of the `INotifyDataErrorInfo` interface and inherits from `ViewModel`.

# SetErrors

To set the errors of a property use the `SetErrors` method. It's important to set the errors every time validation is performed. When no errors exist, set an empty enumeration.

A basic example:
```csharp
private object _myProperty;

public object MyProperty
{
    get => _myProperty;
    set
    {
        if (SetProperty(ref _myProperty, value)
        {
            var errors = new List<string>();
            // perform validation like
            if (MyProperty == null)
                errors.Add("MyProperty should not be null.");
            SetErrors(errors);
        }
    }
}
```

# IsValid

The `IsValid` property is a convenient way to, for example, bind to the `IsEnabled` state of a button without the use of a converter to invert the value of `HasErrors`.