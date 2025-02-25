There are a few gotchas to be aware of as you get on your way with developing with Maui!
# Images
Maui supports `png` images and does not support `svg`. Except that it does... kind of. You can use svg images and this would be the best way to go due to scaling - you'll have better quality. But, you can't simply refer to `image.svg`. All images need to be in `/Resources/Images`. **Do not be tempted to use sub-folders - they're not supported**. To use an svg image, either use .png in lieu of .svg or leave the extension off.

Once you have a few images, your `/Resources/Images` folder will look a little like this.

![image](https://github.com/user-attachments/assets/48fbbcf8-280f-4b8e-8ae2-1bfff6c597a5)

To use one of these images, your xaml will look something like this (note that the extension is png even though the actual file is .svg):
```
<Tab Title="Tab 2" Icon="tab_2.png">
    <ShellContent ContentTemplate="{DataTemplate localTabs:ClipboardView}" Route="clipboard" />
</Tab>
```
Behind the scenes, the .svg is being converted to a .png. As another little oddity, bizarrely in the xaml you can actually put anything you like in front of the image name! Quite why you'd want to is up for discussion, so, don't!