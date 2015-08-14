[test](Action-List#summary)
#Introduction
There are different types of Action that you can use in your test: Page-Scope actions, Element-Scope actions and Browser-Scope actions each operating in their own particular scope i.e. Page-Scope actions operate on an entire web page and either have zero dependancies or require you to be on a valid web page. Element-Scope actions operate on a HTML element, in order for these actions to work you must have previously defined a Page-Scope action that finds an element. Browser-Scope actions perform some kind of browser functionality and generally have no dependancies.

##Input Parameter and Index
Other than having a name, many actions require some additional information in order to work (As nice as it would be to have all actions be atomic this is not always possible). Therefore an Input parameter and Index must also be provided to the action list.

###Input Parameter
if a particular action doesn't actually require an input parameter then it is permissible to leave it blank. In actions that do require one, it represents an action specific piece of data needed to perform that action.

###Index
Find element actions retrieve a list of elements that meet the criterion the user specifies in the input parameter, the Index indicates what elements you wish to select, for instance a value of 0 would mean the first element meeting the criterion, 1 would be the second and so on. Giving a value of -1 would mean you wish to possibly operate on all elements meeting the criterion. This works similarly for page scoped actions, giving an index value of 0 would perform the action on the first element returned by a previous find element action, -1 on all of them, and so forth.

The index may have a different meaning for certain actions so make sure that you know what both the Index and the Input Parameters represenent for a particular action before using it.

#Action List
Here follows the list of currently available actions, sorted by scope. It is worth noting that, in general, all values returned are descriptive strings.

##Browser Scoped Actions
####BrowserQuit
***Description:*** closes the browser instance.  
***Input Parameter:*** none  
***Index:*** does nothing, suggest using 0 as a placeholder convention  
***Returns:*** verification of browser closing.  

####NavigateBack
***Description:*** This is a navigate back action, it attempts to use the back/forward history to navigate back a specified number of times.  
***Input Parameter:*** none  
***Index:*** the number of times to navigate backwards.  
***Returns:*** the number of times navigated backwards and whether the full request was met.  

####NavigateForward
***Description:*** This is a navigate forward action, it attempts to use the back/forward history to navigate forward a specified number of times.  
***Input Parameter:*** none  
***Index:*** the number of times to navigate forwards.  
***Returns:*** the number of times navigated forwards and whether the full request was met.  

####RefreshPage
***Description:*** Refreshes the page.  
***Input Parameter:*** none  
***Index:*** The number of times to refresh the page.  
***Returns:*** the number of times the page was refreshed.  

##Page Scoped Actions
####GetPageSrc
***Description:*** retrieve the HTML source code for the current web page.  
***Input Parameter:*** none  
***Index:*** none, suggest using 0 as a placeholder convention.  
***Returns:*** html source code  

####GetTitle
***Description:*** retrieve the title of the current HTML document.  
***Input Parameter:*** none  
***Index:*** none, suggest using 0 as a placeholder convention.  
***Returns:*** The title of the html document  

####GetURL
***Description:*** retrieve the URL of the current web page.  
***Input Parameter:*** none  
***Index:*** none, suggest using 0 as a placeholder convention.  
***Returns:*** The URL of the html document. 

####FindElementsByClass
***Description:*** searches for elements on the current web page that match the provided 'class' value.  
***Input Parameter:*** a value matching the class of the element you are searching for i.e. if you are searching for an element '<div class="myDiv"></div>` the value you would use would be: myDiv.  
***Index:*** which element to return: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** verification of the element(s) found.  

####FindElementsByCss
***Description:*** searches for elements on the current web page that match the provided CSS selector.  
***Input Parameter:*** a value representing a CSS selector as you would use in a css stylesheet. if you are unfamiliar with CSS selectors [here](http://www.w3schools.com/cssref/css_selectors.asp) is an introduction.  
***Index:*** which element to return: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** verification of the element(s) found.  


####FindElementsById
***Description:*** searches for elements on the current web page that match the provided 'id' value.  
***Input Parameter:*** a value matching the id of the element you are searching for i.e. if you are searching for an element '<div id="myDiv"></div>` the value you would use would be: myDiv.  
***Index:*** which element to return: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** verification of the element(s) found.  

####FindElementsByLinkTxt
***Description:*** Searches for elements on the current web page where the text displayed by the element exactly matches the string provided.  
***Input Parameter:*** The text to match exactly, i.e. for an element `<div>myDiv<div/>` then the value would be myDiv.  
***Index:*** which element to return: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** verification of the element(s) found.  

####FindElementsByName
***Description:*** Searches for elements on the current web page where the input parameter matches the 'name' attribute of the element.  
***Input Parameter:*** The name value to search for i.e. for an element `<div name="myDiv"></div>` the value would be myDiv.
***Index:*** which element to return: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** verification of the element(s) found.  

####FindElementsByPartialLinkTxt
***Description:*** Searches for elements on the current web page where the text displayed by the element partially matches the string provided.  
***Input Parameter:*** The text to match partially, i.e. for an element `<div>myDiv<div/>` then the value could be my or Div or yDi etc.  
***Index:*** which element to return: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** verification of the element(s) found.  

####FindElementsByTagName
***Description:*** searches for an element in the current web page that has a specific tag name.  
***Input Parameter:*** the tag name to look for i.e. for an element '<div></div>` the value would be: div  
***Index:*** which element to return: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** verification of the element(s) found.  

####FindElementsByXpath
***Description:*** searches for an element in the current web page using an XPath query.  
***Input Parameter:*** an [XPath Query](https://en.wikipedia.org/wiki/XPath).  
***Index:*** which element to return: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** verification of the element(s) found.  

####PageClose
***Description:*** closes the current page/tab in the browser, if this is the last page/tab open then it will also close the browser.  
***Input Parameter:*** none  
***Index:*** none, suggest using 0 as a placeholder convention.  
***Returns:*** Verification of the page closing.  

####PageGet
***Description:*** Navigates to a web page.  
***Input Parameter:*** URL of the web page to navigate to including the protocol i.e. http:// https://  
***Index:*** The number of times to load the page.  
***Returns:*** verification of the page navigated to.  

##Element Scoped Actions
In order for the following actions to be succesful a FindElementsBy... action **MUST** have been performed at some point prior to the execution of an element scoped action.

#####Clear
***Description:*** clears the selected element(s), this action will have no effect if the element(s) selected are not text entry elements e.g. `<input></input>` or `<textArea></textArea>`. If it is a valid element it will clear the value currently held within it.  
***Input Parameter:*** none  
***Index:*** which element to clear: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** verification that the element(s) have been cleared.  

####Click
***Description:*** Clicks on the selected element(s).  
***Input Parameter:*** none  
***Index:*** which element to click: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** verification that the element(s) have been clicked.  

####GetAttribute
***Description:*** gets the value of a specified attribute in the current element(s).  
***Input Parameter:*** string representing the attribute you wish to get the value of i.e. href, class, id, etc  
***Index:*** which element to get the attribute value of: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** The value of the selected attribute.  

####GetCssValue
***Description:*** Retrieves the value of the specified CSS property of the current element(s).  
***Input Parameter:*** The name of the CSS property that you wish to find the value of i.e. background, width, margin-top, etc.  
***Index:*** which element to get the CSS property value of: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** The value of the selected CSS property.  

####GetLocation
***Description:*** retrieves the location of the currently selected element(s).
***Input Parameter:*** none
***Index:*** which element to get the location value of: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** the location coordinates of the selected element(s).  

####GetSize
***Description:*** gets the size of the currently selected element(s).  
***Input Parameter:*** none  
***Index:*** which element to get the size value of: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** The size of the currently selected element(s).  

####GetTagName
***Description:*** get the tag name of the currently selected element(s).  
***Input Parameter:*** none  
***Index:*** which element to get the tag name of: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** The tag name of the currently selected element(s).  

####GetText
***Description:*** retrieve the inner html of the selected element(s).  
***Input Parameter:*** none  
***Index:*** which element to get the inner html of: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** The inner html of the currently selected element(s).  

####IsDisplayed
***Description:*** Checks to see if the currently selected element(s) are displayed or not.  
***Input Parameter:*** none  
***Index:*** which element to check: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** true if element is displayed, else false.  

####IsEnabled
***Description:*** Checks to see if the currently selected element(s) are enabled or not.  
***Input Parameter:*** none  
***Index:*** which element to check: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** true if element is enabled, else false.  

####IsSelected
***Description:*** Checks to see if the currently selected element(s) are selected(in the html sense) or not.  
***Input Parameter:*** none  
***Index:*** which element to check: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** true if element is selected, else false.  

####SendKeys
***Description:*** simulates a human typing text into an element.  
***Input Parameter:*** the text that you wish to populate the element with.  
***Index:*** which element to send keystrokes to: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** verification of the text sent.  

####Submit
***Description:*** This will submit a form if the element in question is a form or a form element.  
***Input Parameter:*** none  
***Index:*** which element to send keystrokes to: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** verification of submission.

#Summary
|Action Name                 |Input Parameter                       |Index                                   |
|----------------------------|--------------------------------------|----------------------------------------|
|BrowerQuit                  |none                                  |none                                    |
|Clear                       |none                                  |-1=all elements, 0=first element etc    |
|Click                       |none                                  |-1=all elements, 0=first element etc    |
|FindElementsByClass         |string representing 'class'           |-1=all elements, 0=first element etc    |
|FindElementsByCss           |CSS selector                          |-1=all elements, 0=first element etc    |
|FindElementsById            |String representing 'id'              |-1=all elements, 0=first element etc    |
|FindElementsByLinkTxt       |inner html to exact match             |-1=all elements, 0=first element etc    |
|FindElementsByName          |String representing 'name' attribute  |-1=all elements, 0=first element etc    |
|FindElementsByPartialLinkTxt|inner html to partially match         |-1=all elements, 0=first element etc    |
|FindElementsByTagName       |String representing tag name          |-1=all elements, 0=first element etc    |
|FindElementsByXpath         |XPath query                           |-1=all elements, 0=first element etc    |
|GetAttribute                |Attribute to find value of            |-1=all elements, 0=first element etc    |
|GetCssValue                 |CSS property to find value of         |-1=all elements, 0=first element etc    |
|GetLocation                 |none                                  |-1=all elements, 0=first element etc    |
|GetPageSrc                  |none                                  |none                                    |
|GetSize                     |none                                  |-1=all elements, 0=first element etc    |
|GetTagName                  |none                                  |-1=all elements, 0=first element etc    |
|GetText                     |none                                  |-1=all elements, 0=first element etc    |
|GetTitle                    |none                                  |none                                    |
|GetURL                      |none                                  |none                                    |
|IsDisplayed                 |none                                  |-1=all elements, 0=first element etc    |
|IsEnabled                   |none                                  |-1=all elements, 0=first element etc    |
|IsSelected                  |none                                  |-1=all elements, 0=first element etc    |
|NavigateBack                |none                                  |no of times to perform action           |
|NavigateForward             |none                                  |no or times to perform action           |
|PageClose                   |none                                  |none                                    |
|PageGet                     |URL of page to load                   |no of times to perform action           |
|RefreshPage                 |none                                  |no of times to perform action           |
|SendKeys                    |String representing keystrokes to send|-1=all elements, 0=first element etc    |
|Submit                      |none                                  |-1=all elements, 0=first element etc    |