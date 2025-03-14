Welcome to the MadsMauiBase wiki!

# Colouring & Branding
## Splashscreen
In the csproj file (for example, in the MadsMauiBase project this would be `MadsMauiBase.csproj`), make sure that you have the MauiSplashScreen value added. You are quite limited in what you can have for the splashscreen - an image and a background colour.
```
<ItemGroup>
  <MauiSplashScreen Include="Resources\Splash\splash.svg" Color="#c20912" />
</ItemGroup>
```

# Utilities
## InverseBooleanConverter
Throughout Maui xaml, you can bind a Boolean value to the IsVisible, IsEnabled, IsClickable, etc properties of controls, layouts and cells. This allows you to control the action and visibility of those elements by setting the bound value from the ViewModel. Sometimes though, you need the opposite of the boolean value. This is where the InverseBooleanConverter comes in. 

Take the following label for example. A boolean value called `IsLabelVisible` is set to false. However, if you want to show the label only when `IsLabelVisible=true` then you need the inverse (opposite) value of IsLabelVisible.

```
<Label Text="This is my label" IsVisible="{Binding IsLabelVisible, Converter={StaticResource InverseBooleanConverter}}" />
```