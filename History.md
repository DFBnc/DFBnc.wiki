## Then ########################################################################

DFBnc was originally an IRC Bouncer written in Delphi. It compiled on Linux
(FreePascal) and windows (using both Delphi and FreePascal).

DFBnc Was originally licensed under the ZLIB License, unfortunately this version
had a number of bugs in it (random crashes, odd behaviour etc), and is no longer
available.

## Now #########################################################################

Due to issues with the code and the "random" bugs, the decision was taken to
completely rewrite DFBnc (for the 2nd time), and rather than relying on external
librarys (lsocket and wsocket) and having to test on 3 compilers and work
around the various differences in compilers/platforms by hand it was decided to
be rewriten in Java (which results in much less headaches supporting multiple
platforms), and to use the rock-solid IRC Parser from http://www.dmdirc.com/