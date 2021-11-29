## Class name
PivotCSS

## Purpose / Description
This class contains the properties related to the pivot.css stylesheet.

## Methods
* [SaveToDisk](#savetodisk)

## Properties
* [CDN](#cdn)
* [PathFileName](#pathfilename)
* [Source](#source)
<br>

## Detailed description
The following sections contain a detailed description of the properties and methods.
<br>
<br>

## SaveToDisk

### Description:
Calling this method saves the pivot.css file in the path of the database.

### Sample code:
```vba
BAPT.Scripts.JQueryCSS.SaveToDisk
```

### Related to:
--

## CDN

### Description:
With this property you pass the url of the cdn of pivot.css.

### Default value:
https://cdnjs.cloudflare.com/ajax/libs/pivottable/2.23.0/pivot.min.css

### Sample code:
```vba
BAPT.Scripts.PivotCSS.CDN = "https://cdnjs.cloudflare.com/ajax/libs/pivottable/2.23.0/pivot.min.css"
```
### Related to:
[Source](#Source), [PathFilename](#PathFilename)

## PathFilename

### Description:
With this property you pass the path to the pivot.css file.

### Default value:
CurrentProject.Path & "\pivot.min.css"

### Sample code:
```vba
BAPT.Scripts.PivotCSS.PathFilename = CurrentProject.Path & "\pivot.min.css"
```
### Related to:
[Source](#Source), [CDN](#CDN)

## Source

### Description:
With this property you can specify where the pivot.css file is located.

Possible values are:
* CDN
* LocalFile

When you choose "CDN" then the url in the property [CDN](#CDN) is inserted to the html file.

When you choose "LocalFile" then the path and file name in the property [PathFilename](#PathFilename) is inserted to the html file.

### Default value:
CDN

### Sample code:
```vba
BAPT.Scripts.PivotCSS.Source = ptScriptSource.CDN
```
### Related to:
[CDN](#CDN), [PathFilename](#PathFilename)