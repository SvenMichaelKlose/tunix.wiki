TUNIX Wiki
==========

TUNIX Lisp is a new brand of lightweight Lisp, sparked by the idea of having a usable Lisp on 8-bit machines, as Lisp is the most powerful and expressive general-purpose programming language.  It is also very simple and easy to learn.

Currently it is under heavy development, running on Commodore 8-bit machines and POSIX-compliant environments (Linux, Mac, Windows included).  You can [download a binary release here](https://github.com/SvenMichaelKlose/tunix/releases) containing working Commodore versions and a Linux binary.

To run TUNIX Lisp on a Commodore 8-bit machine, an SD card reader is required due to its overall size. If you are using the [VICE emulator](https://github.com/SvenMichaelKlose/tunix/releases), use the virtual filesystem feature.

# About this document

This example session is setting the path for development: it's extended bit by bit with parts of the interpreter starting to work as desired. The goal is to have a crash-free and minimalistic user interface kids as well as professional developers can have fun with. Yes, Daddy, that box on the attic can serve your breed's education well. It's highly understandable should you want to help with that by contributing to this project. Unlike the Unix version of TUNIX Lisp, the 8-bit versions have some problems yet to be identified.

# Using TUNIX Lisp in VICE

I'll use the Commodore plus/4 version here as it's got just enough free memory to write more than just experimental code, and I'm assuming that you've downloaded the latest release.  When unpacking, a directory called "tunix" will appear, containing subdirectories for the available target machines.  Simply step into one of those and fire up an emulator, or copy the files onto an SD card (or whatever else that is required to run it on a native machine).  As stated before, I'll take Easy Road with VICE on Linux.  Here's how to get it to light up:

~~~sh
unzip tunix.v<whateverTheLatest>.zip
cd tunix/plus4
xplus4 -autostartprgmode 0 -moncommands lisp.lbl lisp
~~~

"-autostartprgmode 0" tells VICE to enable the virtual filesystem, so programs can access the current directory and subdirectories where VICE has been started.  Those files are free as birds and can be messed around with relentlessly.  "-moncommands lisp.lbl" will load the original program symbols for the VICE monitor, so you might be able to [help out](https://github.com/SvenMichaelKlose/tunix/issues) with a hint or two should the program crash, so it can be fixed with less guesses of what might have gone wrong.

# Booting it

The first time the program is started, essential functions are loaded and an image of the environment is created, so next time you start TUNIX Lisp, it'll boot up faster.

![Screenshot from 2024-09-26 17-40-45](https://github.com/user-attachments/assets/f5e555ee-f5a0-4a31-8a65-a81b3d13cafe)
**TUNIX Lisp starting the first time**

![Screenshot from 2024-09-26 17-44-46](https://github.com/user-attachments/assets/9f8e6799-95aa-490c-8bbf-679a6e004a87)
**TUNIX Lisp done with creating the boot image, welcoming you with a "Ready." prompt**

![Screenshot from 2024-09-26 18-09-15](https://github.com/user-attachments/assets/189ee1d8-379b-4a81-aac7-bab2e9020d99)
**Starting it with the boot image already available**

# Calling a function

All that is lodged in that image is a macroexpander and an autoloader.  If a procedure (function, macro, etc.) is missing, the autoloader will try to load a file carrying the name of the missing procedure and the suffix ".lsp" appended.  You'd miss it rather quickly.
Let's call function LS to display the file names of the current directory.  The syntax is "(ls)" - a list with the function name as its sole element.  Because it's not been loaded already there's a little bit of a surprise:

![Screenshot from 2024-09-26 17-50-16](https://github.com/user-attachments/assets/c3ff4b5e-3a32-420e-824b-30c7a3c4b260)
**Loading missing function LS and its dependencies automagically**

As promised, the autoloader grabs "ls.lsp", the name of the function plus the ".lsp" suffix, and tries to execute it, only to find more undefined procedures.  LS finally prints the file names along with their size in blocks and their file type.

You can also watch the functions and variables already in the system by peeking into the value of symbol \*UNIVERSE\*:

![Screenshot from 2024-09-26 17-57-30](https://github.com/user-attachments/assets/813a167f-3da3-46ab-b305-6f9b3055342d)
**Loaded functions (including our requested LS and built-ins)**

Macros are on a separate list attached to symbol \*MACROS\* - thing is that it not only contains the names of the macros.  Each element is a list starting with the macro name, followed by the macro code.  We filter out just the first elements (the macro names) using CARLIST in order to not get overwhelmed by the tree of lists:

![Screenshot from 2024-09-26 18-00-47](https://github.com/user-attachments/assets/16a7d113-024a-473b-8436-b4211bbf16f6)
**Listing available macros**

By the way: There's a procedure reference in the [TUNIX Lisp manual](https://github.com/SvenMichaelKlose/tunix/blob/main/src/bin/lisp/doc/manual.md).