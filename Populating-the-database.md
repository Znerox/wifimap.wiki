Once you have the server set up, you should be ready to import data from wigle.
Run "backup database" in the WiGLE app, which will backup the entire local db from the device to a file called "backup-xxxxxxxxxxxxx.sqlite".
Move that over to your pc (you might have to move it to another folder on the phone to be able to access it over usb from pc). Open the .sqlite file and export each table to a seperate .csv file. On windows [DB Browser for SQLite](https://github.com/sqlitebrowser/sqlitebrowser) is a great tool.
In "DB Browser for SQLite", choose "File, Export, Table(s) as CSV file". Select "location" and "network". You can keep "Column names in the first line" checked, keep "Field separator" at the default ",", and keep "Quote character" at the default ". Under "New line characters", select "Unix: LF (\n)".
Once you have a "network.csv" and a "location.csv" file, those can be imported with the "Upload network file" and "Upload location file" options on the "tools" page.


In "wifimap\js\settings.js" there are several settings that can be changed. Thoose include the center off the map, and the IP address/URL to the site. Those NEED to be set for everything to work correctly. It is also possible to set language. English is default, Norwegian partially supported.

![](https://i.imgur.com/hXsE8fs.png)