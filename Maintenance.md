The Kodi Selective Cleaner offers a set of Kodi database maintenance utilities to provide visibility into your databases as well as performing certain DBA (Database Administrator) functions to improve performance, reduce database disk space etc.  It is highly recommended that you [create a backup](https://github.com/jbinkley60/plugin.program.kscleaner/wiki/Database-Backup) before performing the maintenance functions such as shrink/vacuum or reindexing.  None of these functions should cause any issues with your Kodi database but having a backup is best practice.  Control of whether these maintenance features are available is controlled through the [Maintenance Settings](https://github.com/jbinkley60/plugin.program.kscleaner/wiki/Cleaner-Options#artwork-settings).


Last updated December 24, 2026

When selecting the Database Maintenance option from the main menu a selection dialog menu will appear for selecting which databases and functions to perform.

<img width="1024" height="560" alt="maintenance1" src="https://github.com/user-attachments/assets/86c7d773-3c7d-4339-92d9-2230f092dfd0" />

### Database Statistics

<img width="1024" height="564" alt="maintenance2" src="https://github.com/user-attachments/assets/298a83af-f5e6-4f34-af2e-c20125954778" />

The database statistics option will highlight certain key attributes of the database selected.  

**Physical File Size** - Actual amount of storage on your hard drive, USB stick or SSD that the database is consuming <br>
**Logical DB Size** - Amount of space used in the physical file by the database.  Typically the same size as the physical file <br>
**Logical DB used** - How much of the logical DB size is actually in use.  If this is much smaller that the Logical DB size then shrink/vacuum can be used to recapture the space. <br>
**Database usage** - A percentage calculation of Logical DB size and Logical DB used values <br>

### Database Reindex

Selecting the Video or Music database Reindex menu option performs a background function to rebuild all indexes for the selected database.  This is primarily to improve performance when browsing your Kodi database, looking up actors / artists etc.

There are no options and when completed you will see a popup window telling you the reindexing was successful.  Typically this process takes a few seconds and you will not see any progress indicator.    
  
<img width="1024" height="563" alt="maintenance3" src="https://github.com/user-attachments/assets/6516eb29-1ea8-4a58-b807-674b5afbf0fc" />

The results are also written to the Kodi Selective Cleaner addon logs and can be viewed with the [Log Viewer](https://github.com/jbinkley60/plugin.program.kscleaner/wiki/View-Logs).


<img width="1024" height="565" alt="maintenance4" src="https://github.com/user-attachments/assets/24b279d2-f501-4e93-82d9-6a19f63281b1" />


### Database Vacuum

Similar to reindexing, selecting the Video or Music database shrink/vacuum menu option performs a background function to reclaim unused unused space and can reduce the overall physical file size of the selected database.  This can be helpful for Kodi instances running on devices with limited storage availability.  

There are no options and when completed you will see a popup window telling you the shrink / vacuuming was successful.  Typically this process takes a few seconds and you will not see any progress indicator.    

<img width="1024" height="564" alt="maintenance5" src="https://github.com/user-attachments/assets/23ff427a-6eb6-4d8b-a277-2f3775f20cb8" />

Similarly a log entry is written to show the results of the shrink / vacuum request.  Looking at the statistics before and after can provide the effectiveness on how much space was recaptured.

<br>
<br.
<br>