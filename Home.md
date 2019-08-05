Welcome to the documentation of Smaragd!

For a more detailed explanation of each class, please visit the pages below:
- [[Bindable]]
- [[ViewModel]]
- [[TreeViewModel]]
- [[ValidatingViewModel]]
- [[DialogModel]]
- [[Commands]]

# Overview

This library provides the following classes/interfaces:

## ViewModels

### Interfaces:
- [`IBindable: INotifyPropertyChanging, INotifyPropertyChanged`](https://github.com/nkristek/Smaragd/blob/master/src/Smaragd/ViewModels/IBindable.cs)
- [`IViewModel: IBindable`](https://github.com/nkristek/Smaragd/blob/master/src/Smaragd/ViewModels/IViewModel.cs)
- [`IValidatingViewModel: IViewModel, INotifyDataErrorInfo`](https://github.com/nkristek/Smaragd/blob/master/src/Smaragd/ViewModels/IValidatingViewModel.cs)
- [`IDialogModel: IViewModel`](https://github.com/nkristek/Smaragd/blob/master/src/Smaragd/ViewModels/IDialogModel.cs)
- [`ITreeViewModel: IViewModel`](https://github.com/nkristek/Smaragd/blob/master/src/Smaragd/ViewModels/ITreeViewModel.cs)

### Classes:
- [`Bindable: IBindable`](https://github.com/nkristek/Smaragd/blob/master/src/Smaragd/ViewModels/Bindable.cs)
- [`ViewModel: Bindable, IViewModel`](https://github.com/nkristek/Smaragd/blob/master/src/Smaragd/ViewModels/ViewModel.cs)
- [`ValidatingViewModel: ViewModel, IValidatingViewModel`](https://github.com/nkristek/Smaragd/blob/master/src/Smaragd/ViewModels/ValidatingViewModel.cs)
- [`DialogModel: ValidatingViewModel, IDialogModel`](https://github.com/nkristek/Smaragd/blob/master/src/Smaragd/ViewModels/DialogModel.cs)
- [`TreeViewModel: ViewModel, ITreeViewModel`](https://github.com/nkristek/Smaragd/blob/master/src/Smaragd/ViewModels/TreeViewModel.cs)

## Attributes:

Attributes are usable on properties of classes inheriting from `ViewModel`:
- [`PropertySourceAttribute: Attribute`](https://github.com/nkristek/Smaragd/blob/master/src/Smaragd/Attributes/PropertySourceAttribute.cs)
- [`IsDirtyIgnoredAttribute: Attribute`](https://github.com/nkristek/Smaragd/blob/master/src/Smaragd/Attributes/IsDirtyIgnoredAttribute.cs)
- [`IsReadOnlyIgnoredAttribute: Attribute`](https://github.com/nkristek/Smaragd/blob/master/src/Smaragd/Attributes/IsReadOnlyIgnoredAttribute.cs)

## Commands

### Interfaces:
- [`IAsyncCommand: ICommand`](https://github.com/nkristek/Smaragd/blob/master/src/Smaragd/Commands/IAsyncCommand.cs)
- [`IBindableCommand: ICommand, IBindable`](https://github.com/nkristek/Smaragd/blob/master/src/Smaragd/Commands/IBindableCommand.cs)
- [`IViewModelCommand: IBindableCommand`](https://github.com/nkristek/Smaragd/blob/master/src/Smaragd/Commands/IViewModelCommand.cs)

### Classes:
- [`ViewModelCommand<TViewModel>: Bindable, IViewModelCommand`](https://github.com/nkristek/Smaragd/blob/master/src/Smaragd/Commands/ViewModelCommand.cs)
- [`AsyncViewModelCommand<TViewModel>: Bindable, IViewModelCommand, IAsyncCommand`](https://github.com/nkristek/Smaragd/blob/master/src/Smaragd/Commands/AsyncViewModelCommand.cs)

## Validation

### Interfaces:
- [`IValidation<TValue, TResult>`](https://github.com/nkristek/Smaragd/blob/master/src/Smaragd/Validation/IValidation.cs)

### Classes:
- [`FuncValidation<TValue, TResult>: IValidation<TValue, TResult>`](https://github.com/nkristek/Smaragd/blob/master/src/Smaragd/Validation/FuncValidation.cs)
- [`PredicateValidation<TValue>: IValidation<TValue, bool>`](https://github.com/nkristek/Smaragd/blob/master/src/Smaragd/Validation/PredicateValidation.cs)

## Helpers

- [`WeakReferenceExtensions`](https://github.com/nkristek/Smaragd/blob/master/src/Smaragd/Helpers/WeakReferenceExtensions.cs):
    - `WeakReference<T>.TargetOrDefault<T>()`