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
####Example 1
lets imagine that we want to do the following test:

1. Visit http://www.google.com using firefox web browser.
2. Find all elements with a name attribute of 'q'.
3. find out the tag name of the first element found in step 2.
4. quit the browser.

first identify what will go inside the query strings:  
>`?browser = firefox`  
>
>`?capabilities = <n/a>`  
>
>`?addActions = addActions=PageGet+http://www.google.com+0|FindElementsByName+q+-1|GetTagName++0|BrowserQuit++0`  

When you put this all together (assuming that you are running BeSeenium locally on port 1337) you get a URL:

`http://localhost:1337/results/?browser=firefox&addActions=PageGet+http://www.google.com+0|FindElementsByName+q+-1|GetTagName++0|BrowserQuit++0`

which will print results to the screen something like:
```
BROWSER SET AS: firefox
DESIRED CAPABILITIES: NONE
ACTIONS ADDED: [[PageGet, http://www.google.com, 0], [FindElementsByName, q, -1], [GetTagName, , 0],  
[BrowserQuit, , 0]]
TEST RESULTS: [{navigating to http://www.google.com}, {[[FirefoxDriver: firefox on LINUX   
(04faf179-fc00-429c-a6a1-a4377c3942ba)] -> name: q] , }, {input}, {Quitting...}].
```

####Example2
Imagine that you we want to run the following test:

1. you want to visit `http://www.google.com` using BrowserStack simulating a windows OS using Internet Explorer (you dont care about the versions).
2. you have a BrowserStack userName: bobwilliamson and an automate key: aFdsD34FGD343GHJ
3. once on the page you want to find any elements with the `name` q
4. your paranoid so you want confirmation that all the elements found do actually have the `name` q
5. you then want to submit the value "test" to all elements that match the above.
6. finally quitting the browser

your query strings would be as follows:
>
>`?browser = remote`
>
>`?capabilities = auth+bobwilliamson:aFdsD34FGD343GHJ|os+Windows|browser+IE`
>
>`?addActions = addActions=PageGet+http://www.google.com+0|FindElementsByName+q+-1|GetAttribute+name+-1|SendKeys+test+-1|Submit++-1|BrowserQuit++0`

when you put this all together (again assuming that BeSeenium is running on port 1337 of localhost) your URL should read: 
`http://localhost:1337/results/?browser=remote&capabilities=auth+bobwilliamson:aFdsD34FGD343GHJ|os+Windows|browser+IE&addActions=PageGet+http://www.google.com+0|FindElementsByName+q+-1|GetAttribute+name+-1|SendKeys+test+-1|Submit++-1|BrowserQuit++0`

and assuming that your browserstack username and api key are correct you should get some output like this:
```
BROWSER SET AS: remote
DESIRED CAPABILITIES: [[auth, jonjackson:WDaudZN5Y1eTGPUUozty], [os, Windows], [browser, IE]]
ACTIONS ADDED: [[PageGet, http://www.google.com, 0], [FindElementsByName, q, -1], [GetAttribute, name, -1],
[SendKeys, test, -1], [Submit, , -1], [BrowserQuit, , 0]]
TEST RESULTS: [{navigating to http://www.google.com}, {[[RemoteWebDriver: internet explorer on WINDOWS
(b3356ae06a35922c8260ccd4c7dc0a0d4ab6e768)] -> name: q] , }, {q , }, {all elements populated with: 'test'}, 
{ all elements submited. }, {Quitting...}]

```