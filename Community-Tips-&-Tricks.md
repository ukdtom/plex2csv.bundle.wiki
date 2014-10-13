# Corruption

MattJ from the community had some file corruption problems, causing Plex2CSV to fail, and here's his words on it:

If “Extended” fails in PMS for Windows 8.1:
 
1.  Open the Plex2CSV log file in Word, Notepad, or Wordpad.  The file is usually in folder:
 
“C:\users\<username>\AppData\Local\Plex Media Server\Logs\PMS Plugin Logs” with a file name like “com.plexapp.plugins.Plex2csv.LOG”.  Sort by “Date Modified” to get the latest.
 
2.  Search for “Exception”.  This is where the plugin has stopped and begins to write to the output.
3. Scroll up a little bit to find the failed Media ID number.  It will be the last request for Metadata before the failure and will look something like this (your IP and media ID number will differ):
 
Requesting 'http://127.0.0.1:324...y/metadata/1404'  followed shortly thereafter by the **exception**...
 
**CRITICAL** (logkit:25) - Detected an exception in scanMovieDB Extended
 
4. Copy http://127.0.0.1:324...y/metadata/1404 (your version) to the clipboard.
5. Open any browser and paste the address from the previous step, remembering to remove the ' and to specify the local IP address of the PMS server.  (Note: If your outside your LAN, you'll need to specify the IP address of your router and the port opened to PMS.  See the Plex support page if you don't know how to do this.)   
6. Search for “container=”. If ANY of the container values show `<container=””>`, chances are the file is corrupt.  As the PMS XML is derived from the file, and Plex2CSV depends on the XML to do its business, the corrupt file is causing the failure and not Plex2CSV.
7. Now that you know the file name, try to open the file directly from the library (not using Plex).  If you get an error, you need to fix or delete the file, update your database (make sure the entry is gone), and then run Plex2CSV in “Extended” mode again. 
 
This procedure should also apply for similar errors while running Plex2CSV in "Extreme" and "Extreme 2" modes.
 
Note:  You may have to repeat these steps several times if have a large library and Plex2CSV continues to fail.  The good news is that you’ll be cleaning up your database at the same time.

# Export Path

sandersoni from the community was struggling with getting an export path right on a Synology NAS, where the Plex Server had the needed rights , and here's what he found out:

## Synology
If you are not familiar with how to address your Synology NAS, you can find a valid path by checking the path to of one of your PLEX libraries (Sections), and derive a path from that.
 
Most likely it will look something like: /volume1/video/movies/

(Editors note: Above would work on all server platforms)
