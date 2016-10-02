## Chrome Extensions
WMail is built on Chromium. Unfortunately the support that Google Chrome has for extensions is not available in Chromium. Technically it is possible to add support for extensions in WMail but being able to provide blanket support for one that you can download from the Chrome Web Store is a huge undertaking.

That said, there are some amazing extensions available and it would be great to add support for them. If you're a developer and have an extension that you think would work well in WMail [get in contact with me](https://docs.google.com/forms/d/e/1FAIpQLSfbuoJlMKSxHwtJwYY6ZR0KL2dvWfyx5AODqHMEgWVO2wDrGw/viewform) it would be great to hear from you!

## Why is WMail not signed?
WMail is something I've been doing in my spare time and signing the app costs approximately 99USD per year for OSX and in the region of 199USD per year for other platforms. That makes quite an expensive hobby :-(

## Why is WMail not in the Apple App Store / Windows Store
The app needs to be signed to do this. Take a look at why I haven't signed it

## Why doesn't WMail support auto-updating?
The app needs to be signed to do this. Take a look at why I haven't signed it

## Command line arguments
Starting from version 1.3.8 WMail will respond to command line arguments...
* `--hidden` start WMail with the main hidden `./WMail --hidden`

## Yubico Security Key Support
WMail does support Google two factor authentication however it's unable to support authentication with Yubico Security keys at this time. For more technical information on why, there's some information about this [on electron](https://github.com/electron/electron/issues/3226). If you use a Yubico security key, choose `Try another way to sign in` when prompted to use your key

## Blank pages on Linux
Some users have reported blank sign in pages and blank mailbox windows when using certain hardware and software combinations on Linux. If you are experiencing this you can try toggling the `Disable GPU blacklist` setting which can be found in the settings screen under advanced. After changing this setting you'll need to restart WMail

## I have to sign in everytime I launch WMail
If your Google account is a Google Apps for Work or Education account your organisation might be using a SAML provider to authenticate you. Depending on how they've implemented this your account cookies might not be automatically persisted which is why you get signed out. To help with this try these steps.

* Add your account
* Go to `Settings` then click on the `Accounts` tab
* Select the account that wont stay signed in and then toggle the `Artificially Persist Cookies` option to be on
* Continuing using WMail normally and next time you'll remain signed in

*Added in WMail 1.3.9*

## Where does WMail store user settings and data?
* OSX
 * `~/Library/Application Support/wmail/` e.g. `/Users/john/Library/Application Support/wmail/`
* Windows
 * `C:\Users\<User>\AppData\Roaming\wmail\` e.g. `C:\Users\John Doe\AppData\Roaming\wmail\`
 * `C:\Users\<User>\AppData\Local\wmail\` e.g. `C:\Users\John Doe\AppData\Local\wmail\`
* Linux
 * `~/.local/share/wmail/` e.g. `/home/john/.local/share/wmail/`