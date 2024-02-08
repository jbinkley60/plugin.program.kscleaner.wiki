### Addon Settings


The Kodi selective Cleaner has a few options to support connecting to Local Kodi databases, MySQL databases, limit the number of database backups to keep and to adjust the level of cleaning on the video database files table.  <br>

![settings2](https://github.com/jbinkley60/plugin.program.kscleaner/assets/63779136/2b191c82-b135-469e-ad19-ddea54406500)


<br>

**Number of Database backups** - Selects the number of database backups to keep.  The range is 1-20.  10 is the default. 0 is no limit. <br>
**Select Video Database Type** - Selects the video database type Kodi is using or that you want cleaned.  The default is Kodi local. <br>
**Select Video Database Type** - Selects the music database type Kodi is using - The default is Kodi local.  <br>
**MySQL Video Database Name** - Enter a new value for your MySQL video DB name to override your advancedsettings.xml file name or default.   <br>
**MySQL Video Music Name** - Enter a new value for your MySQL music DB name to override your advancedsettings.xml file name or default.    <br>
**Video DB File Table Strict Cleaning** - Enable to enforce file table entries are matched to movies, music and music video table entries.  The default is disabled. <br>
**Verify MusicDB Triggers** - When enabled Kodi Selective Cleaner will verify and repair any missing triggers in the MusicDB database.  This is to address a Kodi big <br>
**Clean All Tables Option** - This option adds a menu selection to the Video analyzer which allows cleaning all tables at once vs. table-by-table.
<br>


### MySQL Connectivity

The Kodi Selective Cleaner supports analyzing and cleaning both Kodi local databases and MySQL databases.  The two Select Video Database type options allow you to individually select which database type to clean use for both video and music databases.  The option can be the same or different.  The analyzer can easily work with the video database being of one type and the music of another type.  

The option of changing your MySQL database name in the settings becomes available when you select the MySQL database type option for the respective database.  To properly connect to your MySQL database, the Kodi Selective Cleaner has 3 options for defining your database type and name.  

Once you change the database type to MySQL the addon looks at your [advancedsettings.xml](https://kodi.wiki/view/MySQL/Setting_up_Kodi) file to get the proper configuration information.  The addon will grab the host name, IP address, port # and database name from.  It there is a problem connecting to your MySQL server the addon will display a pop dialog box indicating the problem as well as writing an error to the [logging facility](https://github.com/jbinkley60/Kodi-Selective-Cleaner/wiki/View-Logs).

For the actual MySQL database name the order of operation:

* First Check the addon database name values.  
* If they are not Default then the addon will look to the advancedsettings.xml file for a database name in the configuration.  
* If they are not Default a name is found in the advancedsettings.xml file the proper database version number will be appended (i.e. myvideos will become myvideos121).  
* If the addon settings is Default and no name is populated in advancesettings.xml the addon will default to the standard Kodi database names which can be found [found here](https://kodi.wiki/index.php?title=Databases&action=edit&section=4).


 <br>
<br>
<br>


 





  




