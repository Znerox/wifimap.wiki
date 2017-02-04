#####File structure and permissions:
Place the "wifimap" folder on your webserver, and make it available for the users of the map (e.g. make it public if you want public access to the map).
Place the "tools" folder on your webserver, and set up webserver permissions so only those who will upload data to the database can access it.
The "tools" folder include various tools that are used to import data and update the database as needed.
Once  that is done, make sure "../tools/php/uploads" have permission "777" (full access for every user on the system). That is necessary for importing data. Note that currently all files uploaded (imported) are being stored forever, or until overwritten by another file with the same name.


#####Database:
If you are using phpmyadmin you can run everything in "dbsetup" to create the database.
You might have to log out and log in again to see the new database.
It's recommended to create a new user with only access to the "wifimap" database info.
There are a total number of four files named "dbinfo.php" where you need to enter the credentials for the mysql user.
They are located in:
1. ../tools/php/
2. ../wifimap/php
3. ../wifimap/location/php
4. ../wifimap/clients/php


To support uploading big files, and running scripts for a long period of time, change these settings in php.ini
Example from Debian with Apache web server

in the file:
/etc/php5/apache2/php.ini

Find these lines:
```
; Maximum allowed size for uploaded files.
; http://php.net/upload-max-filesize
upload_max_filesize = 2M
```

Change to:
upload_max_filesize = 100M


Find these lines:
```
; Maximum size of POST data that PHP will accept.
; Its value may be 0 to disable the limit. It is ignored if POST data reading
; is disabled through enable_post_data_reading.
; http://php.net/post-max-size
post_max_size = 8M
```

Change to:
post_max_size = 100M


Find these lines:
```
; Maximum execution time of each script, in seconds
; http://php.net/max-execution-time
; Note: This directive is hardcoded to 0 for the CLI SAPI
max_execution_time = 30
```

Change to:
max_execution_time = -1


Find these lines:
```
; Maximum amount of time each script may spend parsing request data. It's a good
; idea to limit this time on productions servers in order to eliminate unexpectedly
; long running scripts.
; Note: This directive is hardcoded to -1 for the CLI SAPI
; Default Value: -1 (Unlimited)
; Development Value: 60 (60 seconds)
; Production Value: 60 (60 seconds)
; http://php.net/max-input-time
max_input_time = 60
```

Change to:
max_input_time = -1


Find these lines:
```
; After this number of seconds, stored data will be seen as 'garbage' and
; cleaned up by the garbage collection process.
; http://php.net/session.gc-maxlifetime
session.gc_maxlifetime = 1440
```

Change to:
session.gc_maxlifetime = 21600



Once that is done, you should be ready to import data from wigle.
One option is to run "backup database" in the wigle app, which will backup the entire local db from the device to a file called "backup-xxxxxxxxxxxxx.sqlite".
Move that over to your pc (you might have to move it to another folder on the phone to be able to access it over usb from pc). Open the .sqlite file and export each table to a seperate .csv file. On windows [DB Browser for SQLite](https://github.com/sqlitebrowser/sqlitebrowser) is a great tool.
In "DB Browser for SQLite", choose "File, Export, Table(s) as CSV file". Select "location" and "network". You can keep "Column names in the first line" checked, keep "Field separator" at the default ",", and keep "Quote character" at the default ". Under "New line characters", select "Unix: LF (\n)".
Once you have a "network.csv" and a "location.csv" file, those can be imported with the "Upload network file" and "Upload location file" options on the "tools" page.


In "wifimap/js/settings.js" there are several settings that can be changed. Thoose include the center off the map, and the IP address/URL to the site. Those NEED to be set for everything to work correctly. It is also possible to set language. English is default, Norwegian partially supported.

![](http://i.imgur.com/hXsE8fs.png)