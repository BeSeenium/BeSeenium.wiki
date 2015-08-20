##Introduction
This class is responsible to setting up the embedded <a target="_blank" href="http://www.eclipse.org/jetty/documentation/current/">Jetty</a> web server. Its responsibilities are:

1. Initialise the server
2. set the server to listen on a specific port (set via command line arguments)
3. Initialise BeSeeniumServlet to listen on `/results`
4. Initialise GUI Servlet to listen on `/` (work in progress)
5. Start the server and join the threads.

####NB//
this page has been left intentionally vague as this class's structure is still in development. Work on responsibility 5 is likely to change the code somewhat.