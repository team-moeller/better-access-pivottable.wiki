## Class name
DataSource

## Purpose / Description
This class contains methods and properties corresponding to the data source for the pivot table.

## Methods
* [Init](#init)
* [UseDemoData](#usedemodata)

## Properties
* [ObjectName](#objectname)
* [Recordset](#recordset)
* [SQLStatement](sqlstatement)
<br>

## Detailed description
The following sections contain a detailed description of the methods and properties.
<br>
<br>
## Init

### Description:
Calling this method, you can init the data source with some optional parameters.

### Parameters
* DataSourceType :: Type of data source
* DataSource  :: Data source object

### Default value:
--

### Sample code:
```vba
myPivot.DataSource.Init (dstTableName, "tbl_DemoData")
```

### Related to:
---


## ObjectName

### Description:
With this property you pass the name of an object that contains the data to be displayed in the pivot table.

You can transfer the name of a table or a query as the ObjectName.

### Default value:
--

### Sample code:
```vba
myPivot.DataSource.ObjectName = "tbl_DemoData"
```
or
```vba
myPivot.DataSource.ObjectName = "qry_DemoData"
```

### Related to:
[Recordset](#Recordset), [SQLStatement](#SQLStatement)

## Recordset

### Description:
With this property you pass an open recordset that contains the data to be displayed in the pivot table.

Recordsets of the type `dao` and `adodb` are accepted.

### Default value:
--

### Sample code:
```vba
Set rst = CurrentDb.OpenRecordset("Select * from tbl_DemoData")
Set myPivot.DataSource.Recordset = rst
```
### Related to:
[ObjectName](#ObjectName), [SQLStatement](#SQLStatement)

## SQLStatement

### Description:
With this property you pass a sql statement that delivers the data to be displayed in the pivot table.

### Default value:
--

### Sample code:
```vba
myPivot.DataSource.SQLStatement = "Select * from tbl_DemoData"
```

### Related to:
[ObjectName](#ObjectName), [Recordset](#Recordset)


## UseDemoData

### Description:
Calling this method, you can some demo data for the data source.

### Parameters
--

### Default value:
--

### Sample code:
```vba
myPivot.DataSource.UseDemoData
```

### Related to:
---