The WebAPI uses only HTTP GET requests and responses to these as its structure to transfer data too-and-from the user, each request is individual and has no bearing on any other request made to a BeSeenium instance, and no user state is stored at any point.

The general form that these requests take is:

`<yourIP>:<portNo>/results?browser=<browser choice>&capabilities=<capabilities list>&addActions=<action list>`

This will be broken down and explained for you in the following sections.

###URL
The first part, `<yourIP>:<portNo>/results` is simply the IP address and port number that BeSeenium is running on followed by /results e.g. `localhost:1337/results` if you were running BeSeenium on your local machine on port 1337.

###Query String
Everything following the URL is the Query string, this is where the magic happens. Currently there are 3 URL parameters that can be populated in order to write a test:

####[[browser|Implemented Browser List]]
`<yourIP>:<portNo>/results?`**`browser=<browser choice>`**`&capabilities=<capabilities list>&addActions=<action list>`   
This URL paramter defines the browser instance that you would like to run the test on, example browser strings are: **firefox, noWindows, and remote**. In the above URL just replace `<browser choice>` with one of [[these|Implemented Browser List]] browser strings.

####[[addActions|Action List]]
`<yourIP>:<portNo>/results?`**`browser=<browser choice>`**`&capabilities=<capabilities list>&addActions=<action list>`  
This URL parameter defines a list actions that you would like to perform, and the order that you would like to perform them in. This query string takes the form:  `name1+inputParameter1+index1|name2+inputParameter2+index2|...|nameN+inputParameterN+indexN`  
where the each action is seperated by a pipe '|' and each action argument is seperated by a plus '+'. It is worth noting that not every action requires an input parameter or index but you can refer to the [[list|Action List]] for a complete description of the various Actions and their required arguments.
Lastly, the order in which you define actions in this URL parameter also defines the order in which they are executed.

####[[capabilities(optional)|Capabilities List]]
`<yourIP>:<portNo>/results?browser=<browser choice>&`**`capabilities=<capabilities list>`**`&addActions=<action list>`  
This URL parameter defines the browser capabilities if the browser is set to `remote`. The order in which they are defined is important if you want to take advantage of the BrowserStack integration. The capabilities query string takes the form:  
`key1+value1|key2+value2|...|keyN+valueN`  
see the [[capabilities|Capabilities List]] page for more details on how to structure the capabilities.

###Example Tests
lets imagine that we want to do the following test:

```url
http://localhost:1337/results/?browser=firefox&addActions=PageGet+http://www.google.com+0|FindElementsByName+q+-1|GetTagName++0|BrowserQuit++0
```