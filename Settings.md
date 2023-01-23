In the top right corner of the application you can open the settings:

![002](https://user-images.githubusercontent.com/17575183/214049555-259a6acc-d028-4978-b569-ba81a31e4250.png)

The settings provide the following options:

1. **Appearance**: The theme of the application (provided by MahApps)
2. **Server list**: The list with your MS Sql servers
3. **Ignore list**: The entries which sould be ignored during the SQL search
4. **Various**: Various settings like the export format
5. **Import / Export**: Import / Export of the settings

![image](https://user-images.githubusercontent.com/17575183/214050288-346ceca4-bee7-4db3-bb27-751b9c66af7f.png)

## Server

### Add a server

To add a new server click on *Add* (Server list)

![image](https://user-images.githubusercontent.com/17575183/214050475-5027a1c2-628d-4095-9165-1f73fc9b313e.png)

1. Enter the name / path of the server
2. If you wan't do select a database hit the button *Connect*, otherwise hit *Ok* to save the entry and close the window
3. Select the desired database
4. Select the *Auto connect* option if you want a connection to the selected database to be created automatically
5. Enter a name of the connection (optional). The name of the connection will be shown in the selection and the application header (if connected)
6. Hit *Ok* to save the entry and close the window

> **NOTE** A maximum of one connection can be entered for one server

### Edit a server

If you wan't to edit a server, select the desired entry and hit the *Edit* button. The rest is like adding a server

### Delete a server

Selected the desired entry and hit the *Delete* button

### Order of the servers

You can change the order of the servers by hitting the *Up* / *Down* buttons

## Ignore list

Entries, which should be ignored / skipped during the search, can be entered under Ignore List

### Add an entry

To add a new entry, selected the desired filter, than insert the desired filter and hit the *Add* button

![image](https://user-images.githubusercontent.com/17575183/214052557-463262ca-c7ed-41d0-9322-39348a54ee02.png)

### Delete an entry

Select the desired entry and hit the *Delete* button

## Various

The various section provides the following values:

- **Copy format**: The format which will be used when you copy (CTRL + C) the content of a grid
- **Search history count**: The count of history entries (0 = infinity)

## Import / Export

Here you can import / export your settings. 

If you select the option *Override existing settings during import*, the import will check if a corresponding entry already exists. If this is the case, the values of the entry will be overwritten.