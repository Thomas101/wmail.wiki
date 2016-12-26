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
WMail will respond to command line arguments...
* `--hidden` (1.3.8+) start WMail with the main hidden Example: `./WMail --hidden`
* `--mailto=mailto:user@email.com` (2.0.8+) parses the mailto url and starts composing to the given user. Also works without the `--mailto=` prefix. Example: `./WMail --mailto=mailto:user@email.com` or `./WMail mailto:user@email.com`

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

When you Artificially Persist your account cookies, you'll still find that you get logged out periodically. If your sign-in provider does not provide a link back to the sign in page, you can right click on your account icon and choose `Re-Authenticate`

*Added in WMail 1.3.9*

## Where does WMail store user settings and data?
* OSX
 * `~/Library/Application Support/wmail/` e.g. `/Users/john/Library/Application Support/wmail/`
* Windows
 * `C:\Users\<User>\AppData\Roaming\wmail\` e.g. `C:\Users\John Doe\AppData\Roaming\wmail\`
 * `C:\Users\<User>\AppData\Local\wmail\` e.g. `C:\Users\John Doe\AppData\Local\wmail\`
* Linux
 * `~/.local/share/wmail/` e.g. `/home/john/.local/share/wmail/`

## Offline support
When thinking about a traditional email client such as Thunderbird, Outlook or Mac Mail, it's quite natural to head offline, queue up a bunch of emails to send and wait until you get back online. These email clients use well standardised protocols such as `POP` and `IMAP` to achieve this and are really great at what they do.

WMail does things in a completely different way. WMail provides a window to the web clients that Google has put so much hard work into (in much the same way Chrome and Firefox does). WMail also adds some sugar and platform integration around unread counts and notifications to make it feel more like a traditional email client.

Taking the two very different implementation methods into account lets swing back to the key question. Could offline support be added to WMail? Technically yes but there's a big clause here. No matter which way you look at adding offline support the effort required is probably going to need a dedicated team of developers. To change the Gmail and Inbox clients that Google have written to support this would either require reimplementing them or heavily (and I mean really heavily) patching them. Adding `POP` or `IMAP` support will require an entire new tech stack, UI and is basically a coding exercise in rewriting the well established traditional clients. Supporting the [Gmail Offline Chrome App](https://chrome.google.com/webstore/detail/gmail-offline/ejidjjhkpiempkbhmpbfngldlkglhimk?hl=en) could be an achievable feat but seeing that Google are [killing Chrome Apps](https://blog.chromium.org/2016/08/from-chrome-apps-to-web.html) and the extension hasn't been updated since 2013, adding support for this will undoubtedly result in support being removed sometime in the near future.