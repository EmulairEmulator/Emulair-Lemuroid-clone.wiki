### Why aren't my games recognized?
There are a lot of reasons for why your games are not recognized:
- the CRC32 doesn't match a database entry;
- the file name doesn't match a database entry;
- the file extension is unsupported;
- your romsets are merged;
- your games are compressed - try uncompressing them; note that Emulair currently doesn't support .7z archives; also, your .zip archives should contain only one file.

### Where does Emulair stores save files?
Currently, Emulair stores save files under "/sdcard/Android/data/com.bigbratan.emulair/files/saves", while states are store stored in "/sdcard/Android/data/com.bigbratan.emulair/files/states". We are working on providing the ability to store save files on other internal or external directories.

### Can I import my save files from Retroarch?
Yes, you can. To do this, simply temporarily disable "Auto save state on correct quit" and copy the content of your Retroarch saves folder into Emulair saves folder.

### Are Sony PS1 multi-disk games supported?
Yes. If you have a multidisk game, you should also provide an .m3u playlist file. It's a simple text file where each line is the disk file name (stored in the same directory with the game). Here's an example .m3u file content for *Metal Gear Solid (USA).m3u*:

```
Metal Gear Solid (USA) (Disc 1).cue
Metal Gear Solid (USA) (Disc 2).cue
```