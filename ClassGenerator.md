Another major part besides the search is the *Class generator* which offers you the possibility to create a C# class out of a database table.

![image](https://user-images.githubusercontent.com/17575183/214068880-b3e8b62e-05e2-467b-a3e4-0799c7424635.png)

The interface is splitted in three sections:

1. **Left**: The list with the available tables / table types
2. **Middle**: The list with the columns of a table / table type
3. **Right**: The options and the result of the generator

## Generate a class

When you've selected the desired table / table type the columns will be shown in the middle. Now you are able to select all needed columns (you can select / unselect all columns with the buttoms below the list). If you wan't you can change the name of a column (*Alias* in the grid). When you've selected all needed columns you can set the options of the generator. The following are provided:

- **Modifier**: The modifier of the class (possible values: `public` - default, `internal`, `protected`, `protected internal`)
- **Class name**: The name of the class (the name of the table will be choosen by default)
- **Namespace**: The desired namespace (optional)
- **Options**
   - **Sealed class**: Adds the sealed modifier
   - **Summary**: Adds an empty summary to the properties / fields
   - **DB Model (EF)**: Creates a class which can be used with *Entity Framework* (needed attributes will be added)
   - **Nullable enabled (.NET 6)**: Adds the `?` operator to properties where the column is nullable (a `string` property / field will also be initialized with `string.Empty`)
   - **Backing field**: Creates a backing field for each property
   - **Use 'SetProperty' method**: Uses the `SetProperty` method of the `ObservableObject` (part of the [CommunityToolkit.Mvvm](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/mvvm/))

When you've set all needed options you can hit the *Generate* button.

### Generate from query

You're also able to generate a class from a SQL query. To do that, hit the button *Generate from query*.

![image](https://user-images.githubusercontent.com/17575183/214071480-9486e43d-342c-4c22-b190-bbc6e6cf1f9a.png)

In the dialog you can specify the query from which the class should be generated.

> **ATTENTION**: Before the class will be generated the query has to be validated (*Validate* button in the bottom). However, only the syntax of the query is validated. It is not checked whether the specified query can really be executed.

For example, the following query is valid, but it's not allowed to have multiple properties within a C# class:

```sql
SELECT
    Id,
    SomeValue,
    OtherId AS SomeValue
FROM
    BlubTable;
```

For this reason, the following message is displayed after validation:

![image](https://user-images.githubusercontent.com/17575183/214072365-55c08ee7-e61a-427e-820b-643047345b18.png)

The generated class looks like this (this class will cause an error because the property `SomeValue` exists twice):

```csharp
/*
 NOTE - Unique property names
 ----------------------------
 In your SQL query are several columns with the same name.
 Since this is not possible in C#, please adjust the column names
 and run the process again.
*/

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace SomeFancy.Namespace
{
    internal sealed class BlubTable : ObservableObject
    {
        /// <summary>
        /// Backing field for <see cref="Id"/>
        /// </summary>
        private int _id;
        
        /// <summary>
        /// Gets or sets the TODO
        /// </summary>
        public int Id
        {
            get => _id;
            set => SetProperty(ref _id, value);
        }

        /// <summary>
        /// Backing field for <see cref="SomeValue"/>
        /// </summary>
        private string _someValue = string.Empty;
        
        /// <summary>
        /// Gets or sets the TODO
        /// </summary>
        public string SomeValue
        {
            get => _someValue;
            set => SetProperty(ref _someValue, value);
        }

        /// <summary>
        /// Backing field for <see cref="SomeValue"/>
        /// </summary>
        private int? _someValue;
        
        /// <summary>
        /// Gets or sets the TODO
        /// </summary>
        public int? SomeValue
        {
            get => _someValue;
            set => SetProperty(ref _someValue, value);
        }
    }
}
```

## Generate multiple classes

If you want to generate multiple classes at once, you can use hit the *Generate multiple* button (on the left side below the list with the tables).

![image](https://user-images.githubusercontent.com/17575183/214235101-b9b75a65-01be-44b9-96dc-57b41e5e6338.png)

This is very much the same as the normal export instead that you're able to generate several class at once.

> **Note**: If you've already edit a table all existing settings (alias, column selection, etc.) will be used during the class generation!
