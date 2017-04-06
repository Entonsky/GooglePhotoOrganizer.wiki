# PROBLEMS

**Unfortunatelly Google disable support some elements of Picassa web API, which this application is based on [[https://developers.google.com/picasa-web/docs/3.0/releasenotes]]. So application currently does not work till Google create a new API.**

# Google photo organizer

[[https://github.com/Entonsky/GooglePhotoOrganizer/blob/master/Screenshot.png|alt=Screenshot]]

## What this program doing?

### 1. This program organize you google photos on your google drive according to file structure on your disk
[[https://github.com/Entonsky/GooglePhotoOrganizer/blob/master/Screenshot2.png|alt=Screenshot2]].<br><br>
In details:
* The program seek for photos and videos on your local drive in folders you selected. **Add folders** to seek in main window.<br>
_For example you have file C:\\**Family\2015-01-03BirthDay**\DSC0001.JPG on your local drive_
* Then the program seek photos in your google drive\Google photos folder (photos should be already uploaded). Your should [[enable google drive photos folder|Enabling-google-drive-photos-folder]] on your google drive, before using the program.<br>
_For example the file GoogleDrive\Gooogle Photos\DSC0001.JPG was on your google drive._
* If same files, ([[compared mainly by filename|File-comparision-algorithm]]), exists, then files will moved to the folder like on your local drive.<br>
_The file will moved to GoogleDrive\Google Photos\\**Family\2015-01-03BigthDay**\DSC0001.JPG._

### 2. The program creates albums with names of local drive folders on your Google photos<br>
_For Example, if you have file C:\Family\\**2015-01-03BirthDay**\DSC0001.JPG, the program create google photos album **2015-01-03BirthDay** and add file DSC0001.JPG to this album._<br>
You can choose subfolders for which albums was not created, and photos will be moved to root folder album of this subfolders.
For this chose in context menu of a folder one of the options:
* Do not make name from folder - photos will be moved to album with name of parent folder of this folder.
* Do not make albums with subfolder names - do not create albums for subfolders, also yous root folder for album name.