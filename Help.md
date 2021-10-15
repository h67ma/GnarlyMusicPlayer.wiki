# Controls #
## Main screen ##
* _Swipe from left_ = show queue
* _Swipe from right_ = show bookmarks

## Main menu ##
* _Search_ - search current directory (with one level of subdirs)
* _Seek/restore track position_ - open seek/restore dialog (playback service must be running)
* _Settings_ - open settings activity

## File explorer ##
* _Directory press_ = open directory
* _Directory/playlist longpress_ = add all tracks from directory/playlist at the end of queue (not including subdirs)
* _Track press_ = add to queue at the end
* _Track longpress_ = open track context menu
* _Back_ = go to parent directory

## Queue ##
* _Inactive track press_ = play
* _Active item press_ = play/pause
* _Swipe right on item_ = remove track from queue
* _Press and drag four-line icon_ = reorder track
* _Longpress track_ = open track context menu

## Bookmarks ##
* _Press bookmark_ = navigate to bookmark location
* _Swipe left on item_ = remove bookmark
* _Press and drag four-line icon_ = reorder bookmark
* _Storage devices button_ = open available storage devices (e.g. internal storage, sd card, pendrive)
* _Add current dir button_ = add currently opened directory to bookmarks list

# Seek/restore track position #
Restore time is saved only for one track. It is saved when notification closes or on manual track switch. Time is not saved when track is 30 seconds or more from beginning or end.

# Album art #
Album art priority: embedded artwork (tags) > Folder.* > Artist.* (only graphical files).

# Bluetooth popping workaround #

Popping/cracking sounds are sometimes produced when the phone is connected to a Bluetooth receiver but haven't played any audio in a while. Bluetooth enters some kind of power saving mode and when the audio comes back, a loud popping sound can be heard, potentially also damaging audio equipment connected to the receiver. If you are experiencing this problem, try enabling the Bluetooth popping workaround in app's settings. The workaround is to play a silent track on repeat when no actual audio is playing. The extra "silent" audio player ignores audio focus, so audio from other apps can be played freely.