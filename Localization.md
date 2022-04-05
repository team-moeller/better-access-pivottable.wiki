## Class name
Localization

## Purpose / Description
This class contains the properties related to the localization and the related script.

## Methods
* none

## Properties
* [CDN](#cdn)
* [Locale](#locale)
* [PathFileName](#pathfilename)
* [Source](#source)
<br>

## Detailed description
The following sections contain a detailed description of the properties and methods.
<br>
<br>
## CDN

### Description:
With this property you pass the url of the cdn of pivot.js.

### Default value:
--

### Sample code:
```vba
myPivot.Localization.CDN = "https://cdnjs.cloudflare.com/ajax/libs/pivottable/2.23.0/pivot.de.min.js"
```
### Related to:
[Source](#Source), [PathFilename](#PathFilename)

## Locale

### Description:
This property controls the localization.

### Default value:
{empty} resulting in "en"

### Sample code:
```vba
myPivot.Localization.Locale = "de"
```

### Related to:
--


## PathFilename

### Description:
With this property you pass the path to the localization file.

### Default value:
CurrentProject.Path & "\pivot.min.js"

### Sample code:
```vba
myPivot.Localization.PathFilename = CurrentProject.Path & "\pivot.min.js"
```
### Related to:
[Source](#Source), [CDN](#CDN)

## Source

### Description:
With this property you can specify where the localization file is located.

Possible values are:
* CDN
* LocalFile

When you choose "CDN" then the url in the property [CDN](#CDN) is inserted to the html file.

When you choose "LocalFile" then the path and file name in the property [PathFilename](#PathFilename) is inserted to the html file.

### Default value:
CDN

### Sample code:
```vba
myPivot.Localization.Source = ptScriptSource.CDN
```
### Related to:
[CDN](#CDN), [PathFilename](#PathFilename)