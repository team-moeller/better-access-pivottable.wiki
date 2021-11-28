## Class name
PivotJS

## Purpose / Description
This class contains the properties related to the pivot.js script.

## Methods
* Init
* [SaveToDisk](#savetodisk)

## Properties
* [CDN](#cdn)
* [PathFileName](#pathfilename)
* [Source](#source)
<br>

## Detailed description
The following sections contains a detailed description of the properties and methods.
<br>
<br>

## SaveToDisk

### Description:
Calling this method saves the pivot.js file in the path of the database.

### Sample code:
```vba
BAPT.Scripts.JQueryJS.SaveToDisk
```

### Related to:
--

## CDN

### Description:
With this property you pass the url of the cdn of pivot.js.

### Default value:
https://cdnjs.cloudflare.com/ajax/libs/pivottable/2.23.0/pivot.min.js

### Sample code:
```vba
BAPT.Scripts.PivotJS.CDN = "https://cdnjs.cloudflare.com/ajax/libs/pivottable/2.23.0/pivot.min.js"
```
### Related to:
[Source](#Source), [PathFilename](#PathFilename)

## PathFilename

### Description:
With this property you pass the path to the pivot.js file.

## Default value:
CurrentProject.Path & "\pivot.min.js"

## Sample code:
```vba
BAPT.Scripts.PivotJS.PathFilename = CurrentProject.Path & "\pivot.min.js"
```
## Related to:
[Source](#Source), [CDN](#CDN)

## Source

## Description:
With this property you can specify where the pivot.js file is located.

Possible values are:
* CDN
* LocalFile

When you choose "CDN" then the url in the property [CDN](#CDN) is inserted to the html file.

When you choose "LocalFile" then the path and file name in the property [PathFilename](#PathFilename) is inserted to the html file.

## Default value:
CDN

## Sample code:
```vba
BAPT.Scripts.PivotJS.Source = ptScriptSource.CDN
```
## Related to:
[CDN](#CDN), [PathFilename](#PathFilename)