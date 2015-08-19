#Introduction
Capabilities are made up of key, value pairs

##BrowserStack Capabilities
The BrowserStack website has a full listing and tutorial of Capabilities for Selenium WebDriver, and for the most part the capabilities strings necessary for BeSeenium are identical, but for the sake of completeness I will include as many relevant details as possible here. (<sup><sub>the below details are taken directly from browserstack's website, with non-relevant info omitted</sub></sup>)

####Desktop Browsers
|Capability(Key)|Values|Description|
|---------------|------|-----------|
|os|WINDOWS, OS X|The Operating system that you wish to test on|
|os_version|Windows: XP, 7, 8 and 8.1, OS X: Snow Leopard, Lion, Mountain Lion, Mavericks, Yosemite |The version of the OS you wiish to test on|
|browser|Firefox, Safari, IE, Chrome, Opera |The browser that you wish to test on|
|browser_version|see BrowserStack's <a href="https://www.browserstack.com/list-of-browsers-and-platforms?product=automate" target="_blank">browser/device list</a> for compatible browser versions|The version of the browser that you wish to test on|

####Mobile Browsers
|Capability(Key)|Values|Description|
|---------------|------|-----------|
|device|see BrowserStack's <a href="https://www.browserstack.com/list-of-browsers-and-platforms?product=automate" target="_blank">browser/device list</a> |The device you wishto test on|
|os|android, ios|the operating system you wish to test under|
|browser|Android, iPad, iPhone| the type of browser you wish to test on|
|deviceOrientation|portrait, landscape|Set the screen orientation of mobile device.|

####Other
|Capability(Key)|Values|Description|
|---------------|------|-----------|
| browserstack.local|true, false |Required if you are testing against internal/local servers.|
| browserstack.debug|true, false |Required if you want to generate screenshots at various steps in your test.|
|resolution|**Windows (XP,7)**: 800x600, 1024x768, 1280x800, 1280x1024, 1366x768, 1440x900, 1680x1050, 1600x1200, 1920x1200, 1920x1080, 2048x1536, **Windows (8,8.1)**: 1024x768, 1280x800, 1280x1024, 1366x768, 1440x900, 1680x1050, 1600x1200, 1920x1200, 1920x1080, 2048x1536, **OS X**: 1024x768, 1280x960, 1280x1024, 1600x1200, 1920x1080|Set the resolution of VM before beginning of your test.|
| browserstack.ie.noFlash|true, false |Use this capability to disable flash on Internet Explorer.|
| browserstack.ie.driver|For IE 9.0 and below, supported values are "2.21" to "2.32", "2.34", "2.37" to "2.41", "2.44", "2.45" and "2.46".  For IE 10.0 and above, supported values are "2.37", "2.39" to "2.41", "2.44", "2.45" and "2.46"|Use this capability to specify the IE webdriver version.|
| browserstack.ie.enablePopups|true, false |Use this capability to enable the popups in IE.|

###Parameter override rules

When specifying both default and BrowserStack-specific capabilities, the following rules define any overrides that take place:

* If browser and browserName are both defined, browser has precedence (except if browserName is either android, iphone, or ipad, in which cases browser is ignored and the default browser on those devices is selected).
* If browser_version and version are both defined, browser_version has precedence.
* If os and platform are both defined, os has precedence.
* Platform and os_version cannot be defined together, if os has not been defined.
* os_version can only be defined when os has been defined.
* The value ANY if given to any parameter is same as the parameter preference not specified.
* default browser is chrome when no browser is passed by the user or the selenium API (implicitly).

###NB//
if you are still confused about the capabilities <a href="https://www.browserstack.com/automate/java#setting-os-and-browser" target="_blank">this tool</a> from browserStack's website may help.

##General Remote Capabilities
not implemented at present...sorry