## Chrome Extensions
WMail is built on Chromium. Unfortunately the support that Google Chrome has for extensions is not available in Chromium. Technically it is possible to add support for extensions in WMail but being able to provide blanket support for one that you can download from the Chrome Web Store is a huge undertaking.

That said, there are some amazing extensions available and it would be great to add support for them. If you're a developer and have an extension that you think would work well in WMail [get in contact with me](https://docs.google.com/forms/d/e/1FAIpQLSfbuoJlMKSxHwtJwYY6ZR0KL2dvWfyx5AODqHMEgWVO2wDrGw/viewform) it would be great to hear from you!

## Why is WMail not signed?
WMail is something I've been doing in my spare time and signing the app costs approximately 99USD per year for OSX and in the region of 199USD per year for other platforms. That makes quite an expensive hobby :-(

## Why is WMail not in the Apple App Store / Windows Store
The app needs to be signed to do this. Take a look at why I haven't signed it

## Why doesn't WMail support auto-updating?
The app needs to be signed to do this. Take a look at why I haven't signed it

## Can I launch the app at login?
Starting from version 1.3.8 you can!
* **OSX** Simply navigate to settings and choose your `Open at Login` mode from the dropdown
* **Linux** Place a small shell script in `/etc/init.d/` to launch WMail. If you want to start in the background pass the `--hidden` argument
* **Windows** Place a shortcut to WMail in the `startup` folder within your start menu. If you want to start in the background pass the `--hidden` argument

## Command line arguments
Starting from version 1.3.8 WMail will respond to command line arguments...
* `--hidden` start WMail with the main hidden `./WMail --hidden`
