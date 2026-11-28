====================================
 DRP Studio  &  EXE Bundler
====================================
 
Two small Python programs. They need no third-party libraries to
run (except for building the .exe and converting icons - see below).
 
 
---------------------------------------------------------------
 DRP Studio - custom Discord Rich Presence
---------------------------------------------------------------
 
Sets your own Discord status: text, images, GIFs, buttons and a
timer. It talks to Discord directly over the local channel (IPC) -
no token or bot required.
 
Features:
  - Two text lines (details and state). Several lines in a field =
    animation: the frames switch one after another.
  - Placeholders in text: {time} - clock, {date} - date,
    {uptime} - running time.
  - Large and small image, each with its own hover text.
    Several images = slideshow (photo 1 -> 2 -> 3).
  - Your own photos and GIFs from files ("Add file..." button):
    the file is uploaded to catbox.moe and the link is inserted
    automatically.
  - Up to two buttons with links (other people can see them).
  - "elapsed 00:00" timer.
 
Notes:
  - catbox links are public - don't upload private photos there.
  - Discord won't update the status too often. 15 seconds per
    frame is reliable; less may be dropped.
  - A GIF from a link usually animates, but that's up to Discord.
  - You won't see your own buttons on your own profile - normal.
