To configure this plug-in, click on the little gear icon on top right, after launching the Channel

### Export Path
When this channel is launched the first time, it'll default to put the exported file in the same directory as the library you are trying to export. To use a custom directory, do the following:

Deselect the setting for "Auto Select Export path to match the section exported"

Creating a directory, and name it like "Export"

On Windows, it could be like: c:\Export

On Linux (QNAP here, but could be others as well) , it could be like /share/MD0_DATA/Export

**Make sure, that the account that runs your Plex Media Server, has full rights to that directory**

Then when launching the Plex2csv Channel, enter the path from above.

During an export, a directory below the export path will be created named Plex2csv, and in here, you'll find the exported csv files following a naming standard of:

Name of Section-TimeStamp.csv

Note: If above fails, then check out the [Community Tips & Tricks](https://github.com/ukdtom/plex2csv.bundle/wiki/Community-Tips-&-Tricks)

### Wrap Lines
Since some fields can be very long, you have the option to wrap the lines, meaning that after "Max line length", the field will continue on a new line

### Movie export level
You can select between 7 different export levels, namely "Level 1" up to "Level 666"
The differences between those levels, is the amount of data extracted for your movie sections, so try them out
To see the difference, look [here](https://github.com/ukdtom/plex2csv.bundle/wiki/Movie-Export-Level)

### TV export level
You can select between 7 different export levels, namely "Level 1" up to "Level 666"
The differences between those levels, is the amount of data extracted for your TV sections
To see the difference, look [here](https://github.com/ukdtom/plex2csv.bundle/wiki/TV-Series-Export-Level)

### Audio export level
You can select between 5 different levels, namely "Level 1" up to "Level 5"
The differences between those levels is the amount of data extracted from Plex.
To see the difference, look [here](https://github.com/ukdtom/plex2csv.bundle/wiki/Audio-Export-Level)

### Photo export level
You can select between 3 different levels, namely "Level 1" up to "Level 3"
The differences between those levels is the amount of data extracted from Plex.
To see the difference, look [here](https://github.com/ukdtom/plex2csv.bundle/wiki/Photo-Export-Level)

### Playlist export level
You can select between "Simple" and "Basic"
The differences between those levels is the amount of data extracted from Plex.
To see the difference, look [here](https://github.com/ukdtom/plex2csv.bundle/wiki/Play-Lists-Export-Level)

### Check if files actually exists
If this is selected, then the fields named "Accessible" and "Exists" will be populated with either one or zerro on the following conditions:
- Movie level 3 or above
- TV-Show level 4 or above
- Audio level 5 or above

Accessible means the file can be read.

Exists means the file exists
(Depending on permissions the two things can be different)

[Back](https://github.com/ukdtom/plex2csv.bundle/wiki)

