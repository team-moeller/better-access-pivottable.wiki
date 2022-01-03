## Class name
Rows

## Purpose / Description
This class contains methods and properties corresponding to rows.

## Methods
* none

## Properties
* [Fields](#fields)
* [Order](#order)
* [ShowTotals](#showtotals)
<br>

## Detailed description
The following sections contain a detailed description of the properties and methods.
<br>
<br>

## Fields

### Description:
With this property you can specify the rows that will be shown in the pivot table.

### Default value:
--

### Sample code:
```vba
myPivot.Columns= "Product ID"
```
### Related to:
[Columns.Fields](columns#fields)

## Order

### Description:
With this property you can control the sort order of the rows.

### Possible values:
- key_a_to_z
- value_a_to_z
- value_z_to_a

### Default value:
key_a_to_z

### Sample code:
```vba
myPivot.Rows.Order = key_a_to_z
```

### Related to:
[Columns.Order](columns#order)

## ShowTotals

### Description:
With this property you can control whether the totals for the rows are shown in the pivot table or not.

### Default value:
True

### Sample code:
```vba
myPivot.Rows.ShowTotals = True
```

### Related to:
[Columns.ShowTotals](columns#showtotals)