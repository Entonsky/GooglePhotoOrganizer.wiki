# Google photo organizer program

[[https://github.com/Entonsky/GooglePhotoOrganizer/blob/master/Screenshot.png|alt=Screenshot]]

## What this program doing?

### 1. This program organize you google photos on your google drive according to file structure on your disk.
, the program will found it in folder GoogleDrive\Gooogle Photos\DSC0001.JPG and move to GoogleDrive\Gooogle Photos\**Family\2015-01-01BirgthDay**\DSC0001.JPG_
[[https://github.com/Entonsky/GooglePhotoOrganizer/blob/master/Screenshot2.png|alt=Screenshot2]].
In details:
* The program seek for photos and videos on your local drive in folders you selected,
_For Example you have file C:\Family\2015-01-01BirgthDay\DSC0001.JPG_
* Then the program seek photos in your google drive\Google photos folder (photos should be already uploaded). Your should [enable google drive photos folder](Enabling-google-drive-photos-folder) [[Enabling-google-drive-photos-folder|alt='enable Google photos folder']] on your google drive, before using the program.
_GoogleDrive\Gooogle Photos\DSC0001.JPG_
* If same files (compared mainly by filename) exists, then files will move to the folder 


### 2. Also it creates albums with names of folders on your disk.

Currently this program do not download photos to google photo. You should
use another program for that (like google photo uploader).

Now there are some issues with video files. Sometimes google do not put it
in google photos folder, so the program skip them too.

If you have questions or suggestions please write to forum on github: