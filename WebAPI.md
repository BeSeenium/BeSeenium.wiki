The WebAPI uses only HTTP GET requests and responses to these as its structure to transfer data too-and-from the user, each request is individual and has no bearing on any other request made to a BeSeenium instance, and no user state is stored at any point.

The general form of that these requests take is:
`<yourIP>:<portNo>/results?browser=<browser choice>&capabilities=<capabilities list>&addActions=<action list>`