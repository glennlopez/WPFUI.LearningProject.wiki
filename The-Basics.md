
<h1  align="center">The Basics</h1>
<br/>

<h2>Passing Object as an Argument</h2>

When creating an event handler, we can pass an object as an argument for context. In the case below, we want to add the **Content** of a **CheckBox** to **Length_TXTBOX.Text**. 

### First Example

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

 If we used **x:Name**, we would need to create an event handler for every CheckBox. A better solution is to pass the object that is using the event handler **"Checked"** using it in context. We do this by casting the **sender** argument as a **CheckBox** and adding its **Content** to Length_TXTBOX.Text


### Second Example
The example below shows that sometimes you need to cast the object multiple times to get to the correct context.


```C
private void ComboBox_SelectionChanged(object sender, SelectionChangedEventArgs e)
{
	/*
	 * A Null check is added to prevent a Null reference exception:
	 *  - NoteTextBox is Null when the application starts
	 */
	 
	if (NoteTextBox == null)
		return;

	NoteTextBox.Text = (String)((ComboBoxItem)((ComboBox)sender).SelectedValue).Content;
}
```

First we cast the **object** argument to a **ComboBox**
> (ComboBox)sender

Then we get the **SelectedValue** for the **ComboBox** using the dot operator
> ((ComboBox)sender).SelectedValue

We take that value and cast it to a **ComboBoxItem**
> (ComboBoxItem)((ComboBox)sender).SelectedValue

And get the **Content** of the **ComboBoxItem** that was selected using the dot operator
> ((ComboBoxItem)((ComboBox)sender).SelectedValue).Content

Finaly we cast the **Content** of the **selected** **ComboBoxItem** in the **ComboBox** to a **String** since NoteTextBox.Text is a string datatype variable.

<h2></h2>