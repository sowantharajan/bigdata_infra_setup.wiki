# **Prerequisite for the Kafka & Spark on Mac OS:**

Kindly skip below steps if you already installed in your machine

## **Install Homebrew**

Open Terminal. Run the following command in Terminal:

`$ /usr/bin/ruby -e “$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)”`

_`Enter the password if asked and continue.`_
_`==> Cleaning up /Library/Caches/Homebrew...`_
_`==> Migrating /Library/Caches/Homebrew to /Users/apple/Library/Caches/Homebrew..`_
_`==> Deleting /Library/Caches/Homebrew...`_
_`Already up-to-date.`_
_`==> Installation successful!`_
  
_`==> Homebrew has enabled anonymous aggregate user behaviour analytics.`_
_`Read the analytics documentation (and how to opt-out) here:`_
  _`http://docs.brew.sh/Analytics.html`_
  
_`==> Next steps:`_
_`- Run `brew help` to get started`_
_`- Further documentation: `_
    _`http://docs.brew.sh`_

## **Install xcode-select**

To install Java, Scala and Apache Spark through command line interface in Terminal, we shall install xcode-select. Enter and run the following command in Terminal :

`$ xcode-select –install`

## **Install Java**

To install Java through command line, enter and run the following command in the Terminal:

`$ brew cask install java`


If your Java application still asks for JRE installation, you might need to reboot or logout/login.
  
Installing this Cask means you have AGREED to the Oracle Binary Code License Agreement for Java SE at
https://www.oracle.com/technetwork/java/javase/terms/license/index.html
  
_`==> Satisfying dependencies`_
_`==> Downloading http://download.oracle.com/otn-pub/java/jdk/8u144-b01/090f390dda`_
_`######################################################################## 100.0%`_
_`==> Verifying checksum for Cask java`_
_`==> Installing Cask java`_
_`==> Running installer for java; your password may be necessary.`_
_`==> Package installers may write to any location; options such as --appdir are i`_
_`Password:`_
_`==> installer: Package name is JDK 8 Update 144`_
_`==> installer: Upgrading at base path /`_
_`==> installer: The upgrade was successful.`_

_`? java was successfully installed!`_
