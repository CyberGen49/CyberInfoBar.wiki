This page will detail the options available in the General Settings file of CyberInfoBar

## The Basics of Setting Variables
In order for these settings to work properly, you have to follow Rainmeter's format of setting variables. Not to worry though, it's simple.

All of CyberInfoBar's settings files will start with some comment lines that provide some information about the file. Comment lines start with a `#` character. These lines aren't read by Rainmeter, so if you accidentally change one of them, it doesn't matter.

After the commented lines comes the variable section indicator, denoted by `[Variables]`. Editing this line will break the file, so refrain from doing so.

Under the variable section indicator are all of the modifiable options. These options may or may not have commented lines above them, but if they do, you should read them before editing the variable. 

To set an option, add its variable name 
```ini
option1=My Content
```

Changing the text before the equals sign will make the variable stop working.

## Options
### Language
Defines the language for the skin to use. Unsupported languages will default to English.

This should be set to a valid [ISO 2 Letter Language Code](https://www.sitepoint.com/iso-2-letter-language-codes/).

* **Valid:** *none*
* **Default:** `en`