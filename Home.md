Welcome to the MadsMauiBase wiki!

## Utilities
## InverseBooleanConverter
Throughout Maui xaml, you can bind a Boolean value to the IsVisible, IsEnabled, IsClickable, etc properties of controls, layouts and cells. This allows you to control the action and visibility of those elements by setting the bound value from the ViewModel. Sometimes though, you need the opposite of the boolean value. This is where the InverseBooleanConverter comes in. 

Take the following label for example. A boolean value called `IsLabelVisible` is set to false. However, if you want to show the label only when `IsLabelVisible=true` then you need the inverse (opposite) value of IsLabelVisible.

```
<Label Text="This is my label" IsVisible="{Binding IsLabelVisible, Converter={StaticResource InverseBooleanConverter}}" />
```