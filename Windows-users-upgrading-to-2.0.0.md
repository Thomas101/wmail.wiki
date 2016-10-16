It's highly recommended that windows users upgrading to version 2.0.0 of WMail uninstall the previous version of WMail first.

### Which versions does this affect?
* WMail 1.3.1
* WMail 1.3.2 - 1.3.6 Prerelease

### What happens if I don't uninstall the previous version of WMail?
You will have two versions of WMail installed. If you find yourself in this scenario, please uninstall the old version

### Does this affect other platforms?
No just windows

### Do I have to do this every time I upgrade WMail?
No, just this one time

### Why do I have to do this?

**In short**, the way that the windows installer is created has been changed to save time and reduce the amount of mistakes that can be made. Unfortunately this breaks compatability with the old installer, which means you need to uninstall the previous version of WMail first

**The long version** is that prior to version 1.3.1 when creating the installers for OSX, Linux and Windows it was a relatively labour intensive job. It could take as long as 3-4 hours to package everything together check it all worked and publish it ready for downloading. This wasn't just waiting time, this was time remembering to rename files correctly, run scripts and build seperate components.

Continuing in this fasion wasn't sustainable (especially now that more distribution channels are being added) so during the pre-release cycle I spent some time writing scripts to bundle the installers automatically. Unfortunately the program that I was using to generate installers for version 1.3.1 doesn't have any way to automatically create them without sitting and creating them manually every time.

I changed the installer that I was using to be able to automatically generate the releases as needed. The new installer is more widley used and has a scriptable interface that has been used over the last few pre-release. The result of this is that I can press go and let the computer do the hard work. This saves time and cuts out the amount of human errors that can be made whilst packaging. This means there shouldn't be any more botched releases and I can spend more time doing the important things.
