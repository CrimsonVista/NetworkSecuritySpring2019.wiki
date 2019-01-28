This page has the reading assignments for the semester.

# Introduction to Python3
Search Google (or your favorite search engine) for two different tutorials for Python3 appropriate for your level. If you've never used Python before, or have little programming experience, an introductory tutorial is fine. If you know a lot about programming, maybe search for something intermediate. You should spend no more than one hour on the reading, but you should implement at least one example from the tutorials and run it.

# Introduction to Sockets in Python
Read the Python documentation for [sockets](https://docs.python.org/3/library/socket.html). Most of this is just API stuff that won't help you to get started. But jump down to the bottom and start with the Example section. Implement the example, run it, and then back up and review some of the API documentation to better understand how the program is.

# Introduction to Asyncio
Asyncio has changed a little for 3.7 and I'm not ready for that yet, so please read the 3.6 documentation for his [module](https://docs.python.org/3.6/library/asyncio.html). There's too much here to read everything. Please focus on "transport and protocols", and especially try out the example of Echo using Protocol class. If you still have some time, look at Futures and Co-routines.

# Introduction to Python Coroutines
Coroutines will blow your mind if you haven't worked with them before. This will take some time to get used to. Please search for ONE readings-based tutorial and ONE youtube video about this topic. Pay special attention to "async def" and "await" (search for these independently if your search for co-routines doesn't bring it up). If your experience is like mine, you will find that most of the examples for async and await are pretty useless. We'll do a real example in class.

# Introduction to HTTP
HTTP is everywhere of course. HTTP is the protocol your computer is using to read this right now. Your next assignment will involved sending HTTP messages over the network and implement a basic web server. You will use your browser to connect to it. So for this reading, you need to learn how HTTP messages are created and the basics of how the protocol works. If you search, you'll find there's a lot of stuff, and not all of it is good, so I recommend [this one](http://etutorials.org/Programming/Pocket+pc+network+programming/Chapter+2.+WinInet/Hypertext+Transfer+Protocol+HTTP+and+HTTPS/). The first half is the most important. Please pay attention to basic get messages and response.

# HTTP Proxy
An HTTP proxy receives an HTTP request at one computer, but forwards it to another. Please read the [Wikipedia article](https://en.wikipedia.org/wiki/HTTP_tunnel) and focus on the "connect" method. You don't need to write the code for the proxy yourself, you can get it out of chapter 7 of the Python Crypto book (link coming soon)