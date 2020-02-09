# Controls #
## Main screen ##
* Swipe from left = show queue
* Swipe from right = show bookmarks

## File explorer ##
* Directory press = open directory
* Directory longpress = add all tracks from directory to queue (not including subdirs)
* Track press = add to queue
* Track longpress = add to queue and play
* Back = go to parent directory

## Queue ##
* Inactive track press = play
* Active item press = control playback (play/pause)
* Swipe right on item = remove track from queue
* Press and drag four-line icon = reorder track

## Bookmarks ##
* Press bookmark = navigate to bookmark location
* Swipe left on item = remove bookmarks
* Press and drag four-line icon = reorder bookmark
* "Storage devices" button opens available storage devices (e.g. internal storage, sd card, pendrive)
* "Add current dir" button adds currently opened directory to bookmarks list

# Search #
Search is context-aware and only searches the currently opened directory, including one level of subdirectories.

# Seek/restore track position #
Restore time is saved only for one track. It is saved when notification closes or on manual track switch. Time is not saved when track is 30 seconds or more from beginning or end.

# Album art #
Album art priority: embedded artwork (tags) > Folder.png > Folder.jpg > Folder.jpeg.

# Granting volume button longpress permission #
For something that should be a default feature it's a lot of hassle to achieve

# Troubleshooting #
* If the playback sometimes stops when a track ends with screen off, and resumes when device is awoken, this might be fault of overly aggressive power management. App uses a wakelock, but it doesn't help much. Disabling "battery optimization" for this app might help (do this in device settings)