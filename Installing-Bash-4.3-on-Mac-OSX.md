#Why Should I Do This?
The version of Bash included with OSX Yosemite is version 3.2.57.  That is *old* - the current version (as of August 30, 2015) is 4.3.42.  The newer versions of Bash include far better functionality and security, so, updating is a bit of a no-brainer.

Additionally, all of the scripts that I write assume Bash version 4.3+, so, if you intend on using these scripts, you'll need that version of Bash.

If you are concerned about upgrading your login shell, don't worry - you don't actually need to do that - you just need to have a copy of Bash 4.3+ in your path before the OSX included Bash executable (version 3.2.57).  Fortunately, if you install the updated version through [Homebrew](http://brew.sh), it will automatically match those requirements.

#Installing Bash Version 4.3+
**This guide is for Mac OSX ONLY**

##A Few Quick Notes
1. You only need to do this once.
2. To Update your shell, run: `brew update && brew upgrade`
  * This is really just a one-line version of the commands used to install updates for your installed Homebrew packages, so you can use this even if you don't install Bash via Homebrew.

##The Instructions
1. If do not have [Homebrew](http://brew.sh) installed, follow the instructions on their homepage, here: [http://brew.sh](http://brew.sh)
2. Run: `brew install bash`
3. If you just want the newer version of Bash available for scripts, you're done.  Otherwise, continue.
4. Run: `[ "$($(which bash) --version | grep -o 'version [0-9]\+' | sed -e 's/version *//g' -e '2,/^$/ d')" -gt "3" ] && echo 'Success!' || echo 'Failure.'`
  * If it printed "Failure.", then it did not detect the correct version of Bash.  Make sure that the `brew install bash` command in Step 2 completed successfully.
  * Otherwise, continue.
5. Run:

    ```bash
    [ -e "$(which bash)" ] && [ "$(grep $(which bash) /etc/shells)" == "" ] && (echo "$(which bash)" | sudo tee -a /etc/shells) > /dev/null; chsh -s "$(which bash)"
    ```
6. Reopen Terminal.