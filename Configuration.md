To configure this plug-in, click on the little gear icon on top right, after launching the Channel

### Export Path
When this channel is launched the first time, you can't select any sections to export before a valid export path has been entered.

So start by creating a directory, and name it like "Export"

On Windows, it could be like: c:\Export

On Linux (QNAP here, but could be others as well) , it could be like /share/MD0_DATA/Export

Make sure, that the account that runs your Plex Media Server, has full rights to that directory

Then when launching the Plex2csv Channel, enter the path from above.

During an export, a directory below the export path will be created named Plex2csv, and in here, you'll find the exported csv files following a naming standard of:

Name of Section-TimeStamp.csv

Note: If above fails, then check out the [Community Tips & Tricks](https://github.com/ukdtom/plex2csv.bundle/wiki/Community-Tips-&-Tricks)

### Wrap Lines
Since some fields can be very long, you have the option to wrap the lines, meaning that after "Max line length", the field will continue on a new line

### Movie export level
You can select between 5 different export levels, namely "Simple", "Basic", "Extended", "Extreme", "Extreme 2" and "Extreme 3"
The differences between those levels, is the amount of data extracted for your movie sections, so try them out
To see the difference, look [here](https://github.com/ukdtom/plex2csv.bundle/wiki/Movie-Export-Level)

### TV export level
You can select between 4 different export levels, namely "Simple", "Basic", "Extended" and "Extreme".
The differences between those levels, is the amount of data extracted for your TV sections
To see the difference, look [here](https://github.com/ukdtom/plex2csv.bundle/wiki/TV-Series-Export-Level)

### Audio export level
You can select between 2 different levels, namly "Simple" and "Basic"
The differences between those levels is the amount of data extracted from Plex.
To see the difference, look [here](https://github.com/ukdtom/plex2csv.bundle/wiki/Audio-Export-Level)

### Authenticate @ plex.tv
If you are using Plex in Home mode, then you need to enable this, and fill in your Plex-Pass credentials
Also if not using Plex in Home mode, but has setup restrictions for network access, and haven't allowed 127.0.0.1/255.255.255.255, then this is also needed

### Delete local stored token, and force new one from plex.tv
Selecting this will cause the local cached authentication token to be deleted, and a new one will be created

[Back](https://github.com/ukdtom/plex2csv.bundle/wiki)

