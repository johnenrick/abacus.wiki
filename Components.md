#Components
Components are _vue-components_ that acts as a plug in that can be used in different modules

##Table
A component used to display data from api in table form. It has the following behavior:  
* List data from API
* Filter data
* Modify row

###Props
**:FILTER_SETTING** _Array_ Contains the settings for the filter  
_snippet:_ tblfltr
```
filterSetting : [{
    name : , //name of the filter, this is also the name of the database column if db_name is not specified
    [options],
}]
```

**:COLUMN_SETTING** _Array_  Contains of columns and its settings in the table  
_snippet:_ tblcol
```
columnSetting : [
  {
    name : "Code"
  },
]
```
|Key|Required|Default|Type|Description|
|---|---|---|---|---|
|name|Yes| |String|The name of the column. It is also the db_name if db_name is not specified|
|db_name|No| underscore(name)|String| The column name in database. Use "." to indicate table. e.g. table_name.column_name|
|type|No|Text|String|The field type of the table row data. See [Field Types](https://github.com/johnenrickplenos/pis/wiki/Field-Types)|
|rowspan|No|2|Int| The rowspan of a table header. If this header has a subheader, use the value 1.|
|colspan|No|1|Int| The colspan of a table header. If the header has a subheader, use a value that correspond to the number of it subheader.|
|value_function|No| |Function| This function is called if the column value is calculated. It accepts an object which contains the value of the whole **_row_**. The function must return the calculated value|
|sub| | | Column Setting Object| Contain column object list for sub column|
