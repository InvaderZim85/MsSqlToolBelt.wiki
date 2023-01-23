The search is the *main* part of the tool.

To search for something enter the desired phrase and hit *Enter* or the *Search* button. 

![image](https://user-images.githubusercontent.com/17575183/214054436-9a66b6e5-0f09-4425-9cbe-ffe83def6b38.png)

The result of the search will be shown below the search box. If you select an entry the content of the entry will be shown below. If you select a table, the preview shows the columns (with some additonal information) of the table:

![image](https://user-images.githubusercontent.com/17575183/214054885-c686e00f-a383-49a2-ab53-468421f73fb3.png)

Here a short explanation of the columns:

| Column | Description |
|---|---|
| Pos. | The position / order of the column in the table |
| Name | The name of the column (obviously) |
| Type | The data type of the column |
| Max. Length | The max. length of the column. This value is a little bit tricky, because it shows the *length* for "text" columns but the needed space (in bit) for other data types like `int`. |
| Precision | The precision of the column (for example how many decimal places) |

| PK | Indicates if the columns is a part of the primary key |
| Index / FK | Indicates if the column is included in an index or is used for a foreign key |
| Identity | Indicates if the column is an identity column (*auto increment* for MySql users 😎) |
| Null | Indicates the column allows null values |
| Computed | Indicates if the content of the column is computed |
| Replicated | Indicates if the column is used in a replication |
| Default | The default value of the column |

If you select a procedure, view, trigger, ... the preview shows the definition of the entry:

![image](https://user-images.githubusercontent.com/17575183/214054832-02114975-2d8f-439a-bb24-77cebc48d14b.png)

## Options

- *Show indexes* (only available if a table with an index is selected): Shows a dialog with all index values of the table (e.G. primary key, foreign key)
- *Copy / Export*: Copies, exports the preview of the table / table type (table preview)
- *Copy*: Copies the content of the preview (SQL preview)
- *History*: Shows you search history (you can also hit CTRL + F while your cursor stays in the search box)