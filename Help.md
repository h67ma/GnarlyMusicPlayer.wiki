# Table of contents #
* [Controls](#controls)
    * [Main screen](#main-screen)
    * [File explorer](#file-explorer)
    * [Queue](#queue)
    * [Bookmarks](#bookmarks)
* [Search](#search)
* [Seek/restore track position](#seekrestore-track-position)
* [Album art](#album-art)
* [Granting volume button longpress permission](#granting-volume-button-longpress-permission)
* [Troubleshooting](#troubleshooting)

# Controls #
## Main screen ##
* _Swipe from left_ = show queue
* _Swipe from right_ = show bookmarks

## File explorer ##
* _Directory press_ = open directory
* _Directory longpress_ = add all tracks from directory to queue (not including subdirs)
* _Track press_ = add to queue
* _Track longpress_ = add to queue and play
* _Back_ = go to parent directory

## Queue ##
* _Inactive track press_ = play
* _Active item press_ = control playback (play/pause)
* _Swipe right on item_ = remove track from queue
* _Press and drag four-line icon_ = reorder track

## Bookmarks ##
* _Press bookmark_ = navigate to bookmark location
* _Swipe left on item_ = remove bookmarks
* _Press and drag four-line icon_ = reorder bookmark
* _Storage devices_ button opens available storage devices (e.g. internal storage, sd card, pendrive)
* _Add current dir_ button adds currently opened directory to bookmarks list

# Search #
Search is context-aware and only searches the currently opened directory, including one level of subdirectories.

# Seek/restore track position #
Restore time is saved only for one track. It is saved when notification closes or on manual track switch. Time is not saved when track is 30 seconds or more from beginning or end.

# Album art #
Album art priority: embedded artwork (tags) > Folder.png > Folder.jpg > Folder.jpeg.

# Granting volume button longpress permission #
This feature is based on [skipTrackLongPressVolume project](https://github.com/Cilenco/skipTrackLongPressVolume). It only works for Oreo or later versions (API 27+).

For something that should be a default feature it's a lot of hassle to achieve. You need to grant a permission via [adb](https://developer.android.com/studio/command-line/adb):

```
adb shell pm grant sancho.gnarlymusicplayer android.permission.SET_VOLUME_KEY_LONG_PRESS_LISTENER
```

To revoke permission, do:

```
adb shell pm revoke sancho.gnarlymusicplayer android.permission.SET_VOLUME_KEY_LONG_PRESS_LISTENER
```

Replace package name with `sancho.gnarlymusicplayer.debug` for debug builds.

# Troubleshooting #
* If the playback sometimes stops when a track ends with screen off, and resumes when device is awoken, this might be fault of overly aggressive power management. App uses a wakelock, but it doesn't help much. Disabling "battery optimization" for this app might help (do this in device settings)