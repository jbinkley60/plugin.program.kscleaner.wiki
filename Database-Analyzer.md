
The Kodi Selective Cleaner offers a powerful table analyzer for tables in the Kodi video and music databases.  It analyzes the selected table looking for unmatched entries in all related tables and providing options for viewing, CSV exporting or cleaning the tables.  

Last updated October 20, 2022

 <br>

### Video DB Data Analyzer

The video analyzer is accessed through the [main menu](https://user-images.githubusercontent.com/63779136/195961096-6f7b8493-70d0-4afe-9068-512394013349.jpg).  Clicking on the menu option will bring up a table selector to choose which table to analyze.

![video_analyzer1](https://user-images.githubusercontent.com/63779136/195961100-86b91924-4afa-4aef-a7e0-86d2b5a345cb.jpg)

Selecting a table will bring up the a selection option for the function to perform.

![video_analyzer2](https://user-images.githubusercontent.com/63779136/195961160-95f3ce5c-c5f3-4017-bd7f-d1075fea9a56.jpg)

This example shows the visual output of the actor_link table and selecting the Analyze Table option.


![video_analyzer5](https://user-images.githubusercontent.com/63779136/196643527-9777baf1-171c-4c30-bc05-e47a9e335d61.jpg)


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
<br>
<br>



 



 

