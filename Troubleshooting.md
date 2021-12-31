## How do you install a local extension?

* Open chrome's extensions menu, by clicking on the icon that looks like a puzzle piece.
* At the bottom of that is a gear icon, and manage extensions. Select that.
* Select the 'Load unpacked' button.

## Chrome can't see the file I downloaded.

You must un-compress this file, then select the folder to install.

## I joined a twoseven page but I see no video and the handy isn't moving.

To sync the video someone must pause and restart it.

## I installed the extension, it says the handy is ready, and I see the video playing but the handy is not moving.

The extension works by watching for changes to the video, which include pause, play, and seek events. If none of these have happened since you installed the extension it does not know what the video is doing. To sync the video someone must pause and restart it.

## The extension says it's ready and I paused and restarted the video, no movement.

Sometimes you have to restart the handy or re-upload the video. I don't know if this is an issue with the handy or the extension.
I will try to have the extension provide more feedback.

## When I play or pause the video locally and then resync, the handy does not react.

Twoseven does not send a message to the console when you resync, therefore the extension cannot react.  
I suggest going to 'Manage Room' and setting 'Can non-admins control their own video playback?' to No.