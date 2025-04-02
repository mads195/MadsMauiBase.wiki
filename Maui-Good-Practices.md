## Rows with actions
Making a row or grid touchable - i.e. like a button but with content that you can configure, not just a text label. This method also avoids inconsistent touches. In the example below, `MyCommand` is fired when someone taps the grid. The grid contains a text `Entry` field and an icon (`Image`). It could just as easily contain a `Label` and an `Image`. The original use-case with this example was to have an `Entry` that was populated by a popup box which itself contained an `Entry` field.

**Good**
```
<Grid Padding="20,0" BackgroundColor="White">
    <Grid.GestureRecognizers>
        <TapGestureRecognizer Command="{Binding MyCommand}" NumberOfTapsRequired="1" />
    </Grid.GestureRecognizers>
    <Label Text="Duration Day" />
    <HorizontalStackLayout HorizontalOptions="End">
        <Entry Placeholder="0" Text="{Binding MyBoundValue}" IsReadOnly="True" HorizontalTextAlignment="End"/>
        <Image Source="edit.png" HeightRequest="16" WidthRequest="16" HorizontalOptions="End" Grid.Column="1"></Image>
    </HorizontalStackLayout>
</Grid>
```

**Bad**
```
<Grid>
    <Grid Padding="20,0" BackgroundColor="White">
        <Label Text="Duration Hour" />
        <HorizontalStackLayout HorizontalOptions="End">
            <Entry Placeholder="0" Text="{Binding MyBoundValue}" IsReadOnly="True" HorizontalTextAlignment="End"/>
            <Image Source="edit.png" HeightRequest="16" WidthRequest="16" HorizontalOptions="End" Grid.Column="1"></Image>
        </HorizontalStackLayout>
    </Grid>
    <Button Command="{Binding MyCommand}"/>
</Grid>
```
