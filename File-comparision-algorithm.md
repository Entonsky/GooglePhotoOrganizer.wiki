# How the program compare files
* First, all files compared by filename. If there are only one file with specific name in local drive and google drive, supposed that this is the same file.
* If there are more then one file with the same name (on local or google drive), the same named files are compared by creation dates. If creation dates and file names are the same, supposed files the same too.
* If the program could not resolve files by creation date and names it try compare by picture height and width (+ file name), or by video duration (for video files). If this options are the same, supposed files are the same.

If this points do not help (exist files with the same names, creation dates, dimensions) the program resolves conflict as folows:
* Dublicates on local drive and files are really the same (by md5 hash) - the program will ask, which folder to move the file on google drive.
* Dublicates by name, date, dimensions on local drive, but files are different by md5 hash - the program will skip such files and notice about in the log section.
* Dublicates on google drive - all this files will moved to the same google drive directory \ google photos album.
