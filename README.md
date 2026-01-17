# Carbureteur
Crypto Ancienne _for_ RealBasic-ereteur

Sister project to [ThisOldCurl](https://github.com/queenkjuul/ThisOldCurl)

This is [Crypto Ancienne](https://github.com/classilla/cryanc), compiled as a shared library with a handful of helper functions added, then wrapped up in a REALbasic library. The shared C library doesn't have to be used with REALbasic, necessarily, and it exposes a pretty simple API. I just don't really know C that well or enjoy working with it very much, and I know there's a small but existent community of people who like writing web apps in REALbasic. When I wrote [Spotify97](https://github.com/queenkjuul/spotify97) I used a proxy server to relay requests from vintage clients to modern APIs. With this project, such a thing will no longer be a necessity. Anyway, point being: you could probably write Python bindings for it pretty easily; I'm not sure what other languages people use on these old Macs.

## Building and Development

To extract a working library, you must endure the hell of Macintosh Programmer's Workshop 😱 one of the most baffling development tools I've ever used. Don't worry, I've done a lot of the hard work and am writing down a lot of what I found.

### Prerequisites

1. Classic Mac OS environment - I use `qemu-ppc` with OS X 10.4.11 Tiger and Classic Mode for development, and various G3/G4 laptops for testing.
2. Mac Programmer's Workshop 3.6b2, ideally the "Fully Updated" version that can be found online. Extract it wherever you like. TODO: Link
3. Carbureteur.sit - this includes the [Crypto Ancienne source code](https://github.com/classilla/cryanc), the [GUSI source code](https://sourceforge.net/project/GUSI), the Carbureteur source code, and a Makefile.

#### Mac Programmer's Workshop
This is a crazy program. Absolutely wild. Let me walk you through a few things:

- The "Worksheet" looks like a text editor, and it even acts like a text editor, for all I know it is _literally_ a text editor, but it is also, secretly, _a shell._
- You may read online that to run a command, you type it into the Worksheet and press Enter. The Worksheet itself may even say the words "Triple-click a line and press Enter to run it." You may do this, time and again, to no effect, and feel deceived. Well, *Return* and *Enter* are not the same thing, silly! To press *Enter* instead of *Return,* you can press Cmd+Return (this works for me in Qemu) or Fn+Return (this works for me on my PowerBook G4)
- The easiest way to `cd` is to take the mouse and go to Directory > Set Directory > _select the directory_ > press "Choose." The easiest way to `pwd` is to take the mouse and go to Directory > Show Directory. Amazing, right?
- MPW Makefiles don't use a `\` to escape a newline, they use some weirdass character that can't be typed on a keyboard and doesn't exist in the Unicode codeset. Why? Because fuck you, Steve was a genius, that's why. So you have to copy-paste this character into the end of every line of your makefile commands (or just make one really long line, I guess, but there's probably some HFS+ limitation on text file line length or some shit)
- MPW Makefiles also requre the use of a c***y little ∱ in the rule definitions that is also impossible to type on the keyboard and is easiest to replicate by connecting a SCSI scanner to your Mac Classic, scanning a page from your old calculus textbook, and pasting the result into MPW.
- Creating a Makefile is done with a GUI which helpfully appends options to the CreateMake command as you select them in the UI, presenting the command in a TextInput field that even more helpfully cannot be manually edited.
- Running a Makefile is done by pressing Cmd+B and typing the name of the target into a pop-up dialog box.

#### Setup

1. Extract `Carbureteur.sit` to somewhere convenient. The root of your HD is a good place, but anywhere you can type the path to without too much headache is fine.
2. Open MPWShell from wherever you put it.
3. First we need to "install" GUSI - this is really just configuring MPW with the GUSI include paths, and there's a script for this:
     1. Directory > Set Directory and choose the GUSI_223 folder within the Carbureteur folder.
     2. Open GUSI_Install.MPW
     3. Press `Enter` (Cmd+Return or Fn+Return) to run the file (maybe you need to place the cursor at the bottom, or maybe you need to Select All first)
     4. It should do its thing. Verify by running `Echo {GUSI}` - it should print the HFS path to your GUSI folder, something like `Macintosh HD:Users:User:Carbureteur:GUSI_223`
4. Now we can build Carbureteur:
     1. Directory > Set Directory and choose the Carbureteur directory (the one containing the Makefile)
     2. Press Cmd+B and in the "Program Name" box, enter "Carbureteur" and press OK
     3. It should do its thing and spit out a shared library file called Carbureteur.
     4. Compiler output will be printed at the bottom of the Worksheet.
5. You can run Cmd+B and input "clean" to clear the directory of artifacts. Most artifacts end up in Build, but MPW places `.makeout` files in the source dir, and Carbureteur the library is itself is output in the source dir as well (it will be removed by `clean`)
