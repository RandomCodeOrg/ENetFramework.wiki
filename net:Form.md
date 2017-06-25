# Description
The `Form` element renders a HTML form element.

## Attributes

| Name        | Type           | Description  |
| ----------- |--------------- |:-------------|
|Method|FormMethodType|**Post**: Specifies that the form should be submitted using a HTTP POST request.<br/>**Get**: Specifies that the form should be submitted using a HTTP GET request.|

## Content
This element can contain
* any framework element
* any xhtml element
* plain text

## Inherits from
[[net:FragmentType]]

# Examples
```xml
<net:Text Content="Your name is: $sessionController.Name$" />
   <net:Form>
      Name: <net:TextBox Value="$Binding(sessionController, 'Name')$" />
      <net:SubmitButton Value="Submit"/>
   </net:Form>
</net:Fragment>
```
This will render a form containing a submit button and an input field bound to the `Name` property of `sessionController`.