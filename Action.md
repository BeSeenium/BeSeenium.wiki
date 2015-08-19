#AbstractAction
All actions are derived from the AbstractAction superclass and **must** implement the method:
```java
public String execute(int n)
```
which contains the gubbins of how that particular action will work. In addition to this, all derived actions inherit the following implementation:
```java
protected ActionData context;

protected AbstractAction(ActionData context)
{this.context = context;}

public ActionData getActionData()
{return this.context;}

public void setActionData(ActionData actionData)
{this.context = actionData}
```

Thus in order to create an action object it is necessary to instanciate it with an ActionData object, in many cases this ActionData will be an empty actionData, and can be replaced at a later point with data that is more meaningful.

#Actions currently implemented
Hereafter follows a list of actions that have already been implemented, along with a basic description valid values of n for the 'execute' method (refered to as 'index') and dependancies for the use of the specific action.

##beseenium.model.pageActions
####BrowserQuit
***Description:*** closes the browser instance.  
***Dependancies:*** none  
***Index:*** does nothing, suggest using 0 as a placeholder convention  
***Returns:*** verification of browser closing.  

####GetPageSrc
***Description:*** retrieve the HTML source code for the current web page.  
***Dependancies:*** none  
***Index:*** none, suggest using 0 as a placeholder convention.  
***Returns:*** html source code  

####GetTitle
***Description:*** retrieve the title of the current HTML document.  
***Dependancies:*** none  
***Index:*** none, suggest using 0 as a placeholder convention.  
***Returns:*** The title of the html document  

####GetURL
***Description:*** retrieve the URL of the current web page.  
***Dependancies:*** none  
***Index:*** none, suggest using 0 as a placeholder convention.  
***Returns:*** The URL of the html document. 

####PageClose
***Description:*** closes the current page/tab in the browser, if this is the last page/tab open then it will also close the browser.  
***Dependancies:*** none  
***Index:*** none, suggest using 0 as a placeholder convention.  
***Returns:*** Verification of the page closing.  

####PageGet
***Description:*** Navigates to a web page.  
***Dependancies:*** URL of the web page to navigate to including the protocol i.e. http:// https://  
***Index:*** The number of times to load the page.  
***Returns:*** verification of the page navigated to.  


##beseenium.model.navigateActions
####NavigateBack
***Description:*** This is a navigate back action, it attempts to use the back/forward history to navigate back a specified number of times.  
***Dependancies:*** none  
***Index:*** the number of times to navigate backwards.  
***Returns:*** the number of times navigated backwards and whether the full request was met.  

####NavigateForward
***Description:*** This is a navigate forward action, it attempts to use the back/forward history to navigate forward a specified number of times.  
***Dependancies:*** none  
***Index:*** the number of times to navigate forwards.  
***Returns:*** the number of times navigated forwards and whether the full request was met.  

####RefreshPage
***Description:*** Refreshes the page.  
***Dependancies:*** none  
***Index:*** The number of times to refresh the page.  
***Returns:*** the number of times the page was refreshed.  

##beseenium.model.findElementActions
####FindElementsByClass
***Description:*** searches for elements on the current web page that match the provided 'class' value.  
***Dependancies:*** a value matching the class of the element you are searching for i.e. if you are searching for an element '<div class="myDiv"></div>` the value you would use would be: myDiv.  
***Index:*** which element to return: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** verification of the element(s) found.  

####FindElementsByCss
***Description:*** searches for elements on the current web page that match the provided CSS selector.  
***Dependancies:*** a value representing a CSS selector as you would use in a css stylesheet. if you are unfamiliar with CSS selectors [here](http://www.w3schools.com/cssref/css_selectors.asp) is an introduction.  
***Index:*** which element to return: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** verification of the element(s) found.  


####FindElementsById
***Description:*** searches for elements on the current web page that match the provided 'id' value.  
***Dependancies:*** a value matching the id of the element you are searching for i.e. if you are searching for an element '<div id="myDiv"></div>` the value you would use would be: myDiv.  
***Index:*** which element to return: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** verification of the element(s) found.  

####FindElementsByLinkTxt
***Description:*** Searches for elements on the current web page where the text displayed by the element exactly matches the string provided.  
***Dependancies:*** The text to match exactly, i.e. for an element `<div>myDiv<div/>` then the value would be myDiv.  
***Index:*** which element to return: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** verification of the element(s) found.  

####FindElementsByName
***Description:*** Searches for elements on the current web page where the input parameter matches the 'name' attribute of the element.  
***Dependancies:*** The name value to search for i.e. for an element `<div name="myDiv"></div>` the value would be myDiv.
***Index:*** which element to return: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** verification of the element(s) found.  

####FindElementsByPartialLinkTxt
***Description:*** Searches for elements on the current web page where the text displayed by the element partially matches the string provided.  
***Dependancies:*** The text to match partially, i.e. for an element `<div>myDiv<div/>` then the value could be my or Div or yDi etc.  
***Index:*** which element to return: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** verification of the element(s) found.  

####FindElementsByTagName
***Description:*** searches for an element in the current web page that has a specific tag name.  
***Dependancies:*** the tag name to look for i.e. for an element '<div></div>` the value would be: div  
***Index:*** which element to return: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** verification of the element(s) found.  

####FindElementsByXpath
***Description:*** searches for an element in the current web page using an XPath query.  
***Dependancies:*** an [XPath Query](https://en.wikipedia.org/wiki/XPath).  
***Index:*** which element to return: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** verification of the element(s) found.  


##beseenium.model.elementActions
#####Clear
***Description:*** clears the selected element(s), this action will have no effect if the element(s) selected are not text entry elements e.g. `<input></input>` or `<textArea></textArea>`. If it is a valid element it will clear the value currently held within it.  
***Dependancies:*** none  
***Index:*** which element to clear: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** verification that the element(s) have been cleared.  

####Click
***Description:*** Clicks on the selected element(s).  
***Dependancies:*** none  
***Index:*** which element to click: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** verification that the element(s) have been clicked.  

####GetAttribute
***Description:*** gets the value of a specified attribute in the current element(s).  
***Dependancies:*** string representing the attribute you wish to get the value of i.e. href, class, id, etc  
***Index:*** which element to get the attribute value of: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** The value of the selected attribute.  

####GetCssValue
***Description:*** Retrieves the value of the specified CSS property of the current element(s).  
***Dependancies:*** The name of the CSS property that you wish to find the value of i.e. background, width, margin-top, etc.  
***Index:*** which element to get the CSS property value of: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** The value of the selected CSS property.  

####GetLocation
***Description:*** retrieves the location of the currently selected element(s).
***Dependancies:*** none
***Index:*** which element to get the location value of: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** the location coordinates of the selected element(s).  

####GetSize
***Description:*** gets the size of the currently selected element(s).  
***Dependancies:*** none  
***Index:*** which element to get the size value of: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** The size of the currently selected element(s).  

####GetTagName
***Description:*** get the tag name of the currently selected element(s).  
***Dependancies:*** none  
***Index:*** which element to get the tag name of: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** The tag name of the currently selected element(s).  

####GetText
***Description:*** retrieve the inner html of the selected element(s).  
***Dependancies:*** none  
***Index:*** which element to get the inner html of: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** The inner html of the currently selected element(s).  

####IsDisplayed
***Description:*** Checks to see if the currently selected element(s) are displayed or not.  
***Dependancies:*** none  
***Index:*** which element to check: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** true if element is displayed, else false.  

####IsEnabled
***Description:*** Checks to see if the currently selected element(s) are enabled or not.  
***Dependancies:*** none  
***Index:*** which element to check: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** true if element is enabled, else false.  

####IsSelected
***Description:*** Checks to see if the currently selected element(s) are selected(in the html sense) or not.  
***Dependancies:*** none  
***Index:*** which element to check: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** true if element is selected, else false.  

####SendKeys
***Description:*** simulates a human typing text into an element.  
***Dependancies:*** the text that you wish to populate the element with.  
***Index:*** which element to send keystrokes to: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** verification of the text sent.  

####Submit
***Description:*** This will submit a form if the element in question is a form or a form element.  
***Dependancies:*** none  
***Index:*** which element to send keystrokes to: -1 = all elements, 0 = first element, 1 = second element etc.  
***Returns:*** verification of submission.