Last updated December 24, 2026

### Addon Settings

### General Settings

The Kodi selective Cleaner has a few options to support connecting to Local Kodi databases, MySQL databases, limit the number of database backups to keep and to adjust the level of cleaning on the video database files table.  <br>

<img width="1288" height="800" alt="setting13" src="https://github.com/user-attachments/assets/46df2997-c596-4c65-9d4e-1e692f0f6c29" />




<br>

**Number of Database backups** - Selects the number of database backups to keep.  The range is 1-20.  10 is the default. 0 is no limit. <br>
**Select Video Database Type** - Selects the video database type Kodi is using or that you want cleaned.  The default is Kodi local. <br>
**Select Video Database Type** - Selects the music database type Kodi is using - The default is Kodi local.  <br>
**MySQL Video Database Name** - Enter a new value for your MySQL video DB name to override your advancedsettings.xml file name or default.   <br>
**MySQL Video Music Name** - Enter a new value for your MySQL music DB name to override your advancedsettings.xml file name or default.    <br>
**Retain Analysis Files** - Enabled keeps all copies of analysis text files and CSV output files.  Disabled only keeps the copies during the current KS Cleaner session and old files are deleted when the addon restarts.  Enabled is default.  This option can be helpful when you are running Kodi on devices with limited storage capacity <br>
**Clean Record text Color** - Select color for database records which will be cleaned.  Blue is default. <br>

<br>


### MySQL Connectivity

The Kodi Selective Cleaner supports analyzing and cleaning both Kodi local databases and MySQL databases.  The two Select Video Database type options allow you to individually select which database type to clean use for both video and music databases.  The option can be the same or different.  The analyzer can easily work with the video database being of one type and the music of another type.  

The option of changing your MySQL database name in the settings becomes available when you select the MySQL database type option for the respective database.  To properly connect to your MySQL database, the Kodi Selective Cleaner has 3 options for defining your database type and name.  

Once you change the database type to MySQL the addon looks at your [advancedsettings.xml](https://kodi.wiki/view/MySQL/Setting_up_Kodi) file to get the proper configuration information.  The addon will grab the host name, IP address, port # and database name from.  It there is a problem connecting to your MySQL server the addon will display a pop dialog box indicating the problem as well as writing an error to the [logging facility](https://github.com/jbinkley60/Kodi-Selective-Cleaner/wiki/View-Logs).

For the actual MySQL database name the order of operation:

* First Check the addon database name values.  
* If they are not Default then the addon will look to the advancedsettings.xml file for a database name in the configuration.  
* If they are not Default a name is found in the advancedsettings.xml file the proper database version number will be appended (i.e. myvideos will become myvideos121).  
* If the addon settings is Default and no name is populated in advancesettings.xml the addon will default to the standard Kodi database names which can be found [found here](https://kodi.wiki/index.php?title=Databases).


 <br>

### Video DB

Settings in this section affect how KS Cleaner works with your Kodi video database.

<img width="1370" height="800" alt="setting14" src="https://github.com/user-attachments/assets/81fb2a3a-183c-4a52-a62b-b01266cad83f" />


**Analyze All Tables Option** - This option adds a menu selection to the Video analyzer which allows analyzing all tables at once vs. table-by-table. You can specify the output format to be either GUI, a text file or both.  Off removes this menu option from the video database analyzer.  Default is GUI.<br>
**Clean All Tables Option** - This option adds a menu selection to the Video analyzer which allows cleaning all tables at once vs. table-by-table. <br>
**Video DB File Table Strict Cleaning** - Enable to enforce file table entries are matched to movies, music and music video table entries.  The default is disabled. <br>
**Video DB Path Table Loose Cleaning** - Enable to reduce path table strictness and check for path entries with just missing parent paths.  See KS Cleaner Wiki for more information.  The default is disabled. <br>
**Duplicate Video Media Analysis** - When enabled adds a Video analyzer option to enable finding duplicate movies, TV episodes and music video items in your Kodi library. You can specify the output format to be either GUI, a text file or both.  Off removes this menu option from the video database analyzer.  Default is GUI.<br> 
**Enhanced Duplicate Episode Analysis** - Normal episode duplicate analysis compares the TV Show, Season and Episode.  Enhanced adds the episode first aired time.  This is to handle situations when multiple TV Shows do not have a unique TV Show name, don't follow the standard Kodi s0xe00x naming standard or show up as false positive duplicates.  Default is disabled. <br>



<br>

### Music DB

Settings in this section affect how KS Cleaner works with your Kodi music database.

<img width="1268" height="800" alt="setting15" src="https://github.com/user-attachments/assets/036443c2-2494-4f0f-beb0-39d5f9428166" />


**Verify MusicDB Triggers** - When enabled Kodi Selective Cleaner will verify and repair any missing triggers in the MusicDB database.  This is to address an earlier Kodi bug which has been fixed in recent releases. Default is disabled.  This feature may be removed at some point in the future.<br>

<br>

### Artwork Settings

The Artwork Settings control how the Kodi Selective Cleaner Video Artwork Validation feature operates.

<img width="1402" height="800" alt="setting12" src="https://github.com/user-attachments/assets/ce942972-ae39-4062-a154-4c5f70aaf137" />

<br>

**Video Artwork Validation** - Enabled adds an additional menu option for validating whether video artwork items exist and an option for cleaning missing artwork.  Default is disabled. <br>
**Detailed Artwork Validation Logging** - Enabled provides detailed artwork validation logging for success, failures and URL based skips.  Disabled only logs artwork validation failures.  Default is disabled.

<br>

### Maintenance Settings

Beginning with version 1.0.10 of the Kodi Selective Cleaner various [Kodi database maintenance tools](https://github.com/jbinkley60/plugin.program.kscleaner/wiki/Maintenance) were added to improve the ability to manage the performance and size of your Kodi databases. These settings control how those various maintenance functions operate and are enabled / disabled.

<img width="1272" height="800" alt="setting16" src="https://github.com/user-attachments/assets/bbaaccd6-08ca-465b-a880-6f6d1b79f129" />


**Database Backup Utilities** - Enabled adds an additional set of menu items to perform various database backup options for Kodi local databases.  Default is enabled. < br>
**Database Maintenance Options** - Enabled adds an additional set of menu items to perform various database maintenance activities for Kodi local databases.  Default is disabled. <br>
**Automatic Database Backup Reminder** - Enabled adds an automatic database backup reminder when performing certain database maintenance activities. Default is enabled. <br>


<br>
<br>


  




