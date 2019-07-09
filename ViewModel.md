The `ViewModel` abstract class provides a base implementation for a viewmodel in the MVVM architecture. It implements the `INotifyPropertyChanging` and `INotifyPropertyChanged` interfaces by inheriting from `Bindable` and has some additional features.

# IsDirty

`ViewModel` implements an `IsDirty` property which is initially **false**.
If the `PropertyChanged` event handler is raised and the `IsDirtyIgnoredAttribute` is not defined on the property (or on notified properties via `PropertySourceAttribute`), `IsDirty` will be set to **true**. 

A basic example:
```csharp
private bool _myProperty;

[IsDirtyIgnored]
public bool MyProperty
{
    get => _myProperty;
    set => SetProperty(ref _myProperty, value);
}
```
    
In this example, when `MyProperty` changes, `IsDirty` will **not** be automatically set to **true**.

Also, if the property implements `INotifyCollectionChanged` and no `IsDirtyIgnoredAttribute` exists, the `ViewModel` will attach itself to the `CollectionChanged` event handler and set `IsDirty` to **true** every time it's raised. When the collection property has a setter, please use the `SetProperty<T>` method to properly detach and attach from the event handler.

# Parent

`ViewModel` implements a `Parent` property which internally uses a `WeakReference<T>` to prevent reference cycles.

# IsReadOnly

`ViewModel` implements an `IsReadOnly` property. If set to **true**, the `SetProperty<T>` methods will no longer set any properties or raise events on the `PropertyChanging` and `PropertyChanged` event handlers.

An exception is the `IsReadOnly` property itself or any property with the `IsReadOnlyAttribute`.

# IsUpdating

`ViewModel` implements an `IsUpdating` property. This property can be used to indicate if the instance is currently being updated.