## Class name
Helper

## Purpose / Description
This class contains some useful helper functions.

## Methods
* [SafeFileToDisk](#safefiletodisk)

## Properties
* none
<br>

## Detailed description
The following sections contain a detailed description of the properties and methods.
<br>
<br>

## SafeFileToDisk

### Description:
With this method you can save one of the script files to disk.

This method is called from the classes related to the scripts.

### Parameters:
**FileName**: filename as stored in hidden table USys_FileData

**Path**: path where the file should be saved

### Sample code:
```vba
myPivot.Helper.SaveFileToDisk("pivot.min.js", CurrentProject.Path)
```

### Related to:
--