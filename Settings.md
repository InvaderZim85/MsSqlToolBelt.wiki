# Settings

You can open the settings via the settings menu item in the title bar:

![image](https://github.com/InvaderZim85/MsSqlToolBelt/assets/17575183/e1d4cca2-8e48-47ca-9644-33c80e514826)

![image](https://github.com/InvaderZim85/MsSqlToolBelt/assets/17575183/49abdf07-8f7d-47f3-af4b-8136f5480f21)

The settings provide the following options:

1. **Appearance**: The theme of the application (default themes provided by [MahApps](https://github.com/MahApps/MahApps.Metro) and you custom theme colors)
2. **Server list**: The list with your MS SQL server connections
3. **Ignore list**: The entries which should be ignored during the search
4. **Various**: Various settings like the export format
4. **Import / Export**: Import / Export of the settings

## Appearance

![image](https://github.com/InvaderZim85/MsSqlToolBelt/assets/17575183/1a4e1c58-0bbe-40c8-9af5-c49726edf8b7)

Here you can make the settings for the accent color. You can choose from a list of standard colors (provided by MahApps) or add your own color.

### Add your own color

To add you own color, click the *Add* button. In the dialog, you have to enter the name for the new color (have to be unique) and select a color via the color picker

![image](https://github.com/InvaderZim85/MsSqlToolBelt/assets/17575183/421ef288-5de5-43a9-b671-1215ca2018ba)

If you have entered all information click on *Ok* to save you custom color or *Cancel* to exit the dialog without saving. Your new color will be appear in the list at the end with `(Custom)` in the name.

**Important**: Depending on the selected color, it may be that some texts / headings are no longer legible. Therefore, pay attention to what color you choose.

### Delete a color

To delete a color, select the color and click on *Delete*.

**Note**: Only custom colors can be deleted.

### Choose a color

Once you have selected a color, click *Save* to save it. If you exit the settings without saving the selected color, the *original* color will be restored.

## Server

![image](https://github.com/InvaderZim85/MsSqlToolBelt/assets/17575183/83ca266f-b390-4547-a8cb-15374bbd7df7)

In the "Server" section, you can manage the connections to the desired servers.

You have the following options here:

1. *Up* / *Down*: Moves a server up or down in connection list (in the main window).
2. *Add*: Adds a new server / connection
3. *Edit*: Edits the selected server / connection
4. *Delete*: Deletes the selected server / connection

### Add a server / connection

To add a new server / conneciton click on *Add*. After that, the server dialog will be opened:

![image](https://github.com/InvaderZim85/MsSqlToolBelt/assets/17575183/ac0d5f20-0e48-43d7-905c-db8a72d4c5ad)

- **Server**: The name / path of the MS SQL Server. For example `(localdb)\MsSqlLocalDb` for a local instance
- **Database*: To load all available databases click on *Connect*. After that you will see all available databases. Now you can select your *favorite* database of the server.
- **Auto connect**: If you activate this option, a connection to the selected database is automatically established when you connect to the server
- **Name**: An optional name which will be shown behind the server name / path.

### Edit a server / connection

Select the desired server / connection and click on *Edit*. The same dialog as under [Add a server / connection](#add-a-server--connection) will be shown.


