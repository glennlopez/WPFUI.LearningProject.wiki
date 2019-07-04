<h1  align="center">The Basics</h1>
<br/>

<h2>Passing Object as an Argument</h2>
When creating an event handler, we can pass an object as an argument for context. In the case below, we want to add the **Content** of a **CheckBox** to **Length_TXTBOX.Text**. 

 of 

**XAML**
```HTML
<StackPanel Margin="5" Grid.Column="1">
	<CheckBox Checked="Checkbox_Checked" x:Name="LatheCheckbox" Content="Lathe"/>
	<CheckBox Checked="Checkbox_Checked" x:Name="DrillCheckbox" Content="Drill"/>
	<CheckBox Checked="Checkbox_Checked" x:Name="FoldCheckbox" Content="Fold"/>
	<CheckBox Checked="Checkbox_Checked" x:Name="RollCheckbox" Content="Roll"/>
	<CheckBox Checked="Checkbox_Checked" x:Name="SawCheckbox" Content="Saw"/>
</StackPanel>
```

**C#**
```c#
private void Checkbox_Checked(object sender, RoutedEventArgs e)
{
	Length_TXTBOX.Text += ((CheckBox)sender).Content;
}
```