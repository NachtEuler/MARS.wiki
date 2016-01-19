This is an ongoing description and partial-blog about the progress of MARS.

***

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