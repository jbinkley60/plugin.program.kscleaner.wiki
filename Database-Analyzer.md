
The Kodi Selective Cleaner offers a powerful table analyzer for tables in the Kodi video and music databases.  It analyzes the selected table looking for unmatched entries in all related tables and providing options for viewing, CSV exporting or cleaning the tables.  

Last updated October 21, 2022

 <br>

### Video DB Data Analyzer

The video analyzer is accessed through the [main menu](https://user-images.githubusercontent.com/63779136/195961096-6f7b8493-70d0-4afe-9068-512394013349.jpg).  Clicking on the menu option will bring up a table selector to choose which table to analyze.

![video_analyzer1](https://user-images.githubusercontent.com/63779136/195961100-86b91924-4afa-4aef-a7e0-86d2b5a345cb.jpg)

Selecting a table will bring up the a selection option for the function to perform.

![video_analyzer2](https://user-images.githubusercontent.com/63779136/195961160-95f3ce5c-c5f3-4017-bd7f-d1075fea9a56.jpg)

This example shows the visual output of the actor_link table and selecting the Analyze Table option.  Note that items which have a blue highlight are orphaned data records and can be cleaned by the clean function.  Items not in blue are simple unmatched data integrity items which should be fixed but are unlikely to cause a problem with normal Kodi operations.  The complete list of items which can be cleaned are found below in the [Details](https://github.com/jbinkley60/Kodi-Selective-Cleaner/wiki/Database-Analyzer/#video-db-data-analyzer-details).   

![video_analyzer6](https://user-images.githubusercontent.com/63779136/196894692-4be9b4c3-05f5-4b6c-ba58-fc9d2f17cd6c.jpg)


If there are no unmatched records found in the table being analyzed a popup notification will appear.   This example is for the actor table.

![video_analyzer4](https://user-images.githubusercontent.com/63779136/195962041-7341b9a7-dd40-4d6b-8f41-eabc272b48cb.jpg)

<br>

### Video DB Data Analyzer Details

For those who want to peek under the covers of the video database analyzer, here is some additional information regarding which tables are evaluated for unmatched data when selecting a Kodi video database table to analyze.

| Table Analyzed         |               Unmatched Analysis                                                            |
|------------------------|---------------------------------------------------------------------------------------------|
| actor                  | Unmatched entries against **actor_link** table                                                  |
| actor_link             | Unmatched entries against **actor, movie, episode, tvshow, musicvideo** and **seasons** tables      |
| art                    | Unmatched entries against **sets, movie, episode, tvshow, musicvideo** and **seasons** tables       |
| director_link          | Unmatched entries against **actor, movie, episode** and **musicvideo** tables                       |
| episode                | Unmatched entries against **files**, rating, path, uniqueid, tvshow and seasons                 |  
| files                  | Unmatched entries against **path** and streamdetails table (audio and video separately)         |
| genre_link             | Unmatched entries against **movie, episode, musicvideo** and **tvshow** tables                      |
| movie                  | Unmatched entries against **files**, rating, path, uniqueid, and sets                           |
| musicvideo             | Unmatched entries against **files** and path                                                    |
| seasons                | Unmatched entries against **episode** and **tvshow** tables                                         |  
| sets                   | Unmatched entries against **movies**                                                            |
| streamdetails          | Unmatched entries against **files**                                                             |
| tag_link               | Unmatched entries against **tag, episode, movie, musicvideo** and **tvshow**                        |  
| tvshows                | Unmatched entries against episode, rating and **seasons**                                       |
| writer_link            | Unmatched entries against **actor, movie** and **episode** tables                                   |

**Bold** unmatched data can be cleaned.  Other unmatched data are data integrity items which should be fixed.     

<br>

### Video DB Data Analyzer CSV Export

In addition to providing a display output, the Video DB Data Analyzer can provide a CSV output of the results for additional analysis.

![video_analyzer2](https://user-images.githubusercontent.com/63779136/195961160-95f3ce5c-c5f3-4017-bd7f-d1075fea9a56.jpg)

selecting the Analyze / CSV export option will run the analyzer followed by a CSV export.  When completed a popup notification dialog will indicate completion and the location of the CSV output file.  
 
![video_analyzer7](https://user-images.githubusercontent.com/63779136/197152049-576485b9-2a71-482c-84b0-c6d3ee5d46b0.jpg)

The CSV files will be named: kscleaner_video_analyzer_ + the table name + a timestamp.   

![video_analyzer8](https://user-images.githubusercontent.com/63779136/197152457-772e5148-b523-428d-9e65-e68bdcac4f98.jpg)

The contents of the CSV file will have the same information as the GUI display and a column named clean which will be a 'Yes' or 'No' indicating whether the Video DB Analyze clean function will remove the unmatched record or not.   



<br>
<br>
<br>



 



 

