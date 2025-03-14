# Popup
Setting the width can be done via the code-behind but when using 100%, remember to divide the display width by the density.

**View**
```
<Grid x:Name="MadsPopupWindow">
</Grid>
```
**Code-Behind**
```
public MadsPopup(MadsPopupViewModel oVmZ)
{
    //...
    MadsPopupWindow.WidthRequest = DeviceDisplay.Current.MainDisplayInfo.Width / DeviceDisplay.Current.MainDisplayInfo.Density;
}
```
