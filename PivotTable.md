## Class name
PivotTable

## Purpose / Description
This class contains the properties and methods directly related to the pivot table.

## Sub-Classes
* [Columns](columns)
* [Rows](rows)

## Methods
* [Init](#init)
* [ShowPivot](#showpivot)

## Properties
* [Aggregator](#aggregator)
* [AggregatorField](#aggregatorfield)
* [Control](#control)
* [DataSourceObjectName](#datasourceobjectname)
* [DisplayIn](#displayin)
* [IsInteractive](#isinteractive)
* [RendererName](#renderername)
* [SaveHtmlFileForDebugging](#savehtmlfilefordebugging)
* [WebBrowserActiveX](#webbrowseractivex)
* [WebBrowserControl](#webbrowsercontrol)
<br>

## Detailed description
The following sections contain a detailed description of the properties and methods.
<br>
<br>
## Aggregator

### Description:
Name of the function which is applied to the pivottable.

### Default value:
Count

### Sample code:
```vba
Set myPivot.Aggregator = "Sum"
```

### Related to:
[AggregatorField](#aggregatorfield)


## AggregatorField

### Description:
Name of the field on which the function is applied.

### Default value:
--

### Sample code:
```vba
Set myPivot.AggregatorField = "ExtendedPrice"
```

### Related to:
[Aggregator](#aggregator)

## Control

### Description:
This property is write only.<br>
This property accepts an object and assigns that control to the appropriate property according to its type.

### Default value:
--

### Sample code:
```vba
Set myPivot.Control = Me.ctlWebbrowser
```

### Related to:
[WebBrowserActiveX](#webbrowseractivex), [WebBrowserControl](#webbrowsercontrol)


## DataSourceObjectName

### Description:
With this property you pass the name of an object that contains the data to be displayed in the pivot table.

You can transfer the name of a table or a query as the DataSourceObject.

### Default value:
--

### Sample code:
```vba
myPivot.DataSourceObjectName = "tbl_Demo_Data"
```
or
```vba
myPivot.DataSourceObjectName = "qry_Demo_Data"
```

### Related to:
--

## DisplayIn

### Description:
Here you can specify where the pivot table is shown.
The following values are available:
* chWebBrowserControl
* chWebBrowserActiveX
* chSystemBrowser

### Default value:
chWebbrowserControl

### Sample code:
```vba
myPivot.DisplayIn = chDisplayIn.chWebbrowserControl
```

### Related to:
[ShowPivot](#showpivot), [Control](#control)


## Init

### Description:
This method is called by via the BAPT__Factory, when a new instance of BAPT_PivotTable is created

### Parameters
- WebBrowserControl

### Sample code:
```vba
myPivot.Init Me.ctlBrowser
```

### Related to:
--


## IsInteractive

### Description:
With this property you can specify if the pivot table is interactive.

In an interactive pivot table the user can interact with the data.

If the pivot table is not interactive the data is only shown and cannot be rearranged.

### Default value:
True

### Sample code:
```vba
myPivot.IsInteractive= True
```

### Related to:
--


## RendererName

### Description:
Specifies how the pivotable is rendered.

### Default value:
Table

### Sample code:
```vba
Set myPivot.RendererName = "Heatmap"
```

### Related to:
---


## SaveHtmlFileForDebugging

### Description:
When set to true the html string is saved in a file for debugging.<br>
Path: Current Project<br>
Filename: BetterAccessChart_{WebBrowserControlName}.html

### Default value:
False

### Sample code:
```vba
myPivot.SaveHtmlFileForDebugging = True
```

### Related to:
--


## ShowPivot

### Description:
Calling this method creates the pivot table and displays it in the control specified via "DisplayIn" property.

### Sample code:
```vba
myPivot.ShowPivot
```

### Related to:
[DisplayIn](#displayin)


## WebBrowserActiveX

### Description:
In this property you pass a reference to the web browser activex control in which the pivot table is to be displayed.<br>
By setting this property the value for the property [DisplayIn](#displayin) is set to "chWebBrowserActiveX".

### Default value:
--

### Sample code:
```vba
Set myPivot.WebBrowserActiveX= Me.ctlWebbrowserActiveX
```

### Related to:
[DisplayIn](#displayin), [Control](#control), [WebBrowserControl](#webbrowsercontrol)


## WebBrowserControl

### Description:
In this property you pass a reference to the web browser control in which the pivot table is to be displayed.<br>
By setting this property the value for the property [DisplayIn](#displayin) is set to "chWebBrowserControl".

### Default value:
--

### Sample code:
```vba
Set myPivot.WebBrowserControl= Me.ctlWebbrowser
```

### Related to:
[DisplayIn](#displayin), [Control](#control), [WebBrowserActiveX](#webbrowseractivex)