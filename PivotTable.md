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
* [IsInteractive](#isinteractive)
* [RendererName](#renderername)
* [SaveHtmlFileForDebugging](#savehtmlfilefordebugging)
* [ShowInBrowser](#showinbrowser)
<br>

## Detailed description
The following sections contain a detailed description of the properties and methods.
<br>
<br>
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

## ShowPivot

### Description:
Calling this method creates the pivot table and displays it in the webbrowser control.

### Sample code:
```vba
myPivot.ShowPivot
```

### Related to:
--


## ShowInBrowser

### Description:
When set to true the internet explorer is launched and the pivot table is shown there.

### Default value:
False

### Sample code:
```vba
myPivot.ShowInBrowser = True
```

### Related to:
--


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


## ShowInBrowser

### Description:
When set to true the internet explorer is launched and the pivot table is shown there.

### Default value:
False

### Sample code:
```vba
myPivot.ShowInBrowser = True
```

### Related to:
--
