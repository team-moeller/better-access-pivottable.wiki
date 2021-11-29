## Class name
JQueryJS

## Purpose / Description
This class contains the properties related to the jquery.js script.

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
Calling this method saves the jquery.js file in the path of the database.

### Sample code:
```vba
BAPT.Scripts.JQueryJS.SaveToDisk
```

### Related to:
--

## CDN

### Description:
With this property you pass the url of the cdn of jquery.js.

### Default value:
https://cdnjs.cloudflare.com/ajax/libs/jquery/1.11.2/jquery.min.js

### Sample code:
```vba
BAPT.Scripts.JQueryJS.CDN = "https://cdnjs.cloudflare.com/ajax/libs/jquery/1.11.2/jquery.min.js"
```
### Related to:
[Source](#Source), [PathFilename](#PathFilename)

## PathFilename

### Description:
With this property you pass the path to the jquery.js file.

### Default value:
CurrentProject.Path & "\jquery.min.js"

### Sample code:
```vba
BAPT.Scripts.JQueryJS.PathFilename = CurrentProject.Path & "\jquery.min.js"
```
### Related to:
[Source](#Source), [CDN](#CDN)

## Source

### Description:
With this property you can specify where the jquery.js file is located.

Possible values are:
* CDN
* LocalFile

When you choose "CDN" then the url in the property [CDN](#CDN) is inserted to the html file.

When you choose "LocalFile" then the path and file name in the property [PathFilename](#PathFilename) is inserted to the html file.

### Default value:
CDN

### Sample code:
```vba
BAPT.Scripts.JQueryJS.Source = ptScriptSource.CDN
```
### Related to:
[CDN](#CDN), [PathFilename](#PathFilename)