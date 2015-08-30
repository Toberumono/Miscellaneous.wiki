#Why Should I Do This?
The version of Bash included with OSX Yosemite is version 3.2.57.  That is *old* - the current version (as of August 30, 2015) is 4.3.42.  The newer versions of Bash include far better functionality and security, so, updating is a bit of a no-brainer.

Additionally, all of the scripts that I write assume Bash version 4.3+, so, if you intend on using these scripts, you'll need that version of Bash.

If you are concerned about upgrading your login shell, don't worry - you don't actually need to do that - you just need to have a copy of Bash 4.3+ in your path before the OSX included Bash executable (version 3.2.57).  Fortunately, if you install the updated version through [Homebrew](http://brew.sh), it will automatically match those requirements.

#Installing Bash Version 4.3+
**This guide is for Mac OSX ONLY**

1. If do not have [Homebrew](http://brew.sh) installed, follow the instructions on their homepage, here: [http://brew.sh](http://brew.sh)
2. Run: `brew install bash`
3. If you just want the newer version of Bash available for scripts, you're done.  Otherwise, continue.
