##Introduction
ActionData objects are really just a collection of data that different actions need in order to be executed: a WebElement, an input parameter, and a WebDriver.
- The WebElement is a Selenium object that represents a html element such as `<div id=... etc></div>` or <p></p> etc, and is used by some actions to query for data or to operate on.
- The input parameter has different meanings depending on the action in play at any particular point in time, for a findElementsBy... action, it represents a search parameter: class, css, xpath and so on. for GetAttribute it represents the attribute you wish to find the value of, and so on.
- The WebDriver is a representation of the browser that you wish to test with.

###Usage
ActionData objects are used by actions and that is it, they can be constructed with or without a WebDriver as an argument depending on the need: and are passed from action to action possibly being modified in the process, allowing you to chain actions together to form a test. e.g. the first action will get a web page, the next will find an element, the third will get an attribute from that element etc etc. Without the ActionObject this chain of actions would not be able to work.