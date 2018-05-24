![](https://github.com/NinjaFoot/Artax-XAX-/blob/master/ArtaxLogoBlacktext.png) 

##  Artax Mac Wallet Guide: Missing Libraries

If the Artax Mac wallet presents an error upon first starting it, you may be missing a library that is required for the application to run. This guide will install the required library on your mac in a few simple steps.

### Install Homebrew (brew) on your Mac and use it to install the missing libraries.
1. Open a Terminal window, paste the following **as one line**, and hit the return key on your keyboard:<BR><BR>
`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

2. Once the download and install process is completed, you will use brew to install the missing libraries. Paste the following into the Terminal window and hit the return key on your keyboard:<BR><BR>
`brew install boost`

3. Reopen your Artax-Qt application.

More information about Homebrew can be found at [https://brew.sh](https://brew.sh)