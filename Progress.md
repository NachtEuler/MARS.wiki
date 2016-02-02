This is an ongoing description and partial-blog about the progress of MARS.

***

**Feb 2nd, 2016**

Tested Catalogue with real data. The current test loads data files a directory into a catalogue (with real paths & hashes, but fake extra data and ids). The first catalogue is written to and read from a file to produce a second catalogue. Both catalogues are printed via PrintStreams for a readable version. The second catalogue is written to a second catalogue file. Both catalogue files and print files are compared in the console to ensure data is identical. The whole process took nearly 7 mins to complete on music library, almost all of which is spent loading files from the directory and computing hashes.


**Feb 1st, 2016**

Minor test of Catalogue to make sure all data is written to the file where we think it is. Manually checked individual bytes of a one record catalogue containing a hypothetical "Some\Path\Some.File" file. Glossary working as Collection of it's meanings. 


**Jan 27th, 2016**

Wrote generic methods to read and write lots of data from buffer and channel based on draft from Catalogue. Need to make Glossary a collection or drop use of Collection.

**Jan 26th, 2016**

Working NIO. Wrote most of the code this morning and the test this evening. Reading buffers is bit more difficult than expected, since part of record may be left in them. Surely there is an elegant solution. Parameters for the test are file-name and seed for random data. Random data is written to and read from the file, then printed output and input together for comparison. The file can also be checked with a hex editor to read one part at a time. Clean it all up tomorrow.

**Jan 25th, 2016**

Conceived and coded Glossary to answer question 12. Another option would be to out records in a tree-structure themselves mirroring the file system and build paths when reading, which may save more space but may be difficult to deal with in the long run. Currently I plan to keep paths in glossary while the program is used.

To avoid issues in 11 I've swapped to using unique id's rather than names. Also, I really wanted to say an index was just another catalogue and have only one class, but at present the answer to 10 is no. Unique ids make index's having special fields even more valuable, and incidences once put in use cannot be seriously modified (mostly because other archives depend on the unique id being the same and I don't presently wish to devise a system to show when an id has been deleted, also the spirit of an archive to store indefinitely anyway so it should not be an issue).

Hopefully I am close enough to a final design to really start coding. My current ambition is to get a working catalogue this week.


**Jan 20th, 2016**

Tentative answer to earlier design questions:
 2. Yes. It's a little bit more fun to tackle these abstractions; and while presently needless in my network may prove useful in the future, e.g. I may want a smaller device like a phone to get data from computer as well as an external hard-drive.
 3. No. This is should be easier to add latter, but MARS should operate by handing down files only.
 4. MARS should not modify archives when comping from them (as it require download and upload and creates synchronization issues). As such it should be read-only in some way, but controlling user actions on the files directly seems out of the question for now.
 5. Nothing for now.
 6. Not unless the destinations of copies are specified in some further detail.
 7. Either or.
 9. I am leaning to three levels of control, never overwrite files, overwrite files only when the size changes, overwrite files when the hash changes. The main though behind using size is that I don't care about things like star-ratings in mp3.

 New questions:
 10. Should master indices be integrated with catalogues?
 11. How important is having unique names for files and how do I get around it, what happens for instance if two archives give different files the same name, what does a user archive do with the second file?
 12. Explicit list for things like location will obviously be included many redundancies; if an Artist/Album folder has 10 tracks and an Artist has 10 Album folders in our archive, then the Artist folder appears 100 times. How should these redundancies be reduced?



**Jan 19th, 2016**

Serious issues with the way my router ignores NTFS attributes and permission have caused me to waste a lot of time looking for some means of write-protection to secure personal backups. It is very tempting to add an old computer running a server, but this is rather contrary to my initial aim. In the meantime I'm working on code to find duplicate files, some of the checksum stuff may end up on MARS.

**Jan 11th, 2016**

Start of MARS development. I have already copied loads of music from CDs (as part of a Christmas present) and handfuls of recordings from records and cassettes which still need to be broken into usable tracks and put somewhere, years worth of photos that generally don't need to be on a computer, etc. etc. As such, I've spent the past week playing with my router (which does have a simple embedded media-server, though not to my liking) and windows network discovery options (which while viable would mean manual accessing everything, though of course I'm not sure if Sync options would be sufficient). This option, automating things myself, seems to like the best solution as well as the most educational.

Before the programming itself can get underway I will want a fairly clear idea of the following:

 1. How does MARS describe which data belongs in a users catalogue, the file structure is important but what about meta data and tags, do I need to be able to exclude subfolders, etc.?
 2. Do I need to plan for a single computer being served (particular to a single directory like My Music) by multiple MARS archives?
 3. Should a MARS archive look for or notify someone about content on their computer suitable for but not in the archive (though obviously I don't want MARS to automatically change the archive)?
 4. Should the archive be read-only or password protected or encrypted in some way?
 5. What should MARS do with archive content not in user catalogues to ensure there is at least one back-up of the whole archive distributed amongst other devices?
 6. Should a single catalogue serve multiple destinations and if so how?
 7. How should MARS be run, either at the users command or automatically?
 8. How to ensure MARS only runs on the right network and archive, especially if running automatically?
 9. Should MARS ever overwrite user content, and if so when and how?

This requires a lot of thinking, a little tinkering, and some diagrams... so for now I'll be doing laundry.