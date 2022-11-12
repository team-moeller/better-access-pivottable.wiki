## Class name
Font

## Purpose / Description
This class contains methods and properties corresponding to the font.

## Methods
* none

## Properties
* [Color](#color)
* [Family](#family)
* [IsBold](#isbold)
* [IsItalic](#isitalic)
* [Size](#size)
<br>

## Detailed description
The following sections contain a detailed description of the methods and properties.
<br>
<br>

## Color

### Description:
With this property you can specify the font color. By default, the font color is black.

You can specify the background color in four ways:
* rgba-code: rgba(77,22,66,0.5)
* rgb-code: rgb(128,255,73)
* hex-code: #FF77A1
* color name: green

### Default value:
{empty}, which leads to black

### Sample code:
```vba
myChart.Chart.DataLabels.Font.Color = "red"
```

### Related to:
[Family](#family), [Size](#size)

## Family

### Description:
With this property you can specify the font family. By default, the font family is "Arial".

### Default value:
{empty}, which leads to "Arial"

### Sample code:
```vba
myChart.DataLabels.Font.Family = "Calibri"
```

### Related to:
[Color](#color), [Size](#size)

## IsBold

### Description:
With this property you can specify if the font is bold. By default, it is false.

### Default value:
False

### Sample code:
```vba
myChart.DataLabels.Font.IsBold = True
```

### Related to:
[Family](#family), [Color](#color)

## IsItalic

## Description:
With this property you can specify if the font is italic. By default, it is false.

## Default value:
False

## Sample code:
```vba
myChart.DataLabels.Font.IsItalic = True
```

## Related to:
[Family](#family), [Color](#color)

## Size

### Description:
With this property you can specify the font size. By default, the font size is 12.

### Default value:
{empty}, which leads to 12

### Sample code:
```vba
myChart.DataLabels.Font.Size = 14
```

### Related to:
[Family](#family), [Color](#color)