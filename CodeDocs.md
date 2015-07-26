#Introduction
The code is divided into three main areas: Model, View and Controller. I've never really been sure what the official stance is regarding MVC, it doesnt appear to be a pattern(in the sense of command, singleton etc) as much as a way of organising code in a logical way and making sure that the coupling between these code sections is as minimal as possible. This is the way in which 'MVC' is used in this project. In addition to this, a GOF [[command pattern|https://dzone.com/articles/design-patterns-command]](java tutorial) distributed over all three sections, this will be explained later.

###[[Model|Model]]
The Model consists of  BeSeenium.model(and sub packages). The classes contained in this package provide a wrapper for the [[Selenium WebDriver API|http://www.seleniumhq.org/projects/webdriver/]] that unifies the functionality as a shallow hierarchy of Actions, as well as an ActionData class that contains all the relevent data for a specific action to be performed.

###[[Controller|Controller]]
The Controller is contained in the BeSeenium.controller package. It provides factory classes for the creation of Actions and ActionData objects as well as an ActionController class that stores a series of Actions and executes them sequentially(a test case).

###[[View|View]]
The View is contained in the BeSeenium.view package. The design and structure is yet to be decided, but as it currently stands the idea is to use the [[Jetty servlet container|http://www.eclipse.org/jetty/documentation/current/]] to hold servlets and static html to provide gui functionality.