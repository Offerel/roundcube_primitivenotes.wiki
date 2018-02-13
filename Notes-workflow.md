# Notes on the desktop

On the desktop there are quite a lot of programs with which you can edit notes in Markdown format. I personally use the program [QOwnNotes](https://github.com/pbek/QOwnNotes) on my PC. This program is available for Windows, Linux and the Mac. There are many ways to get the note files to your PC. You can synchronize them, for example with programs like [GoodSync](https://www.goodsync.com/). Or you can mount the directory with the notes directly into the system as a drive via a WebDAV share. Thus the notes always remain syncronous with PrimitivNotes.  

For QOwnNotes I added a [script](https://github.com/Offerel/roundcube_primitivenotes/blob/master/helper/QOwnNotes/note-tagging.qml) in the helpers directory. With this script you can easily import the tags into QOwnNotes and attach them to your note.

# Using the notes under Android

Since I was faced with the problem of how to use the notes under Android, I would like to explain to you how I solved it. 

Under Android I use notes in Markdown format. That's why I set this as the default in the Roundcube plugin. Under Android there are several programs that can display and edit Markdown. [Epsilon Notes](https://play.google.com/store/apps/details?id=com.ekartoyev.enotes) works best for my needs. This program searches for notes in an adjustable directory on the device. You copy all notes into a corresponding folder on the device and set its path in Epsilon Notes.

Epsilon Notes itself, cannot synchronize the notes. However, you can also synchronize the folder of the notes with sync apps. You can use the [Synchronize Ultimate](https://play.google.com/store/apps/details?id=com.icecoldapps.synchronizeultimate) or [FolderSync](https://play.google.com/store/apps/details?id=dk.tacit.android.foldersync.lite) apps for this purpose. Both have a variety of supported protocols and services. Both can be used to synchronize at intervals or immediately after a change and to set various conditions and exceptions.

Since I also use PDF files, I wanted to use them on Android as well. But there was a problem here. The notes were displayed in Epsilon Notes in the list, but there was an error message so that the note could not be loaded. The Adobe Reader was probably to blame. After I had defined the [Google PDF Viewer](https://play.google.com/store/apps/details?id=com.google.android.apps.pdfviewer) as the default PDF viewer, the call from Epsilon Notes also worked.