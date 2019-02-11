# Exercise 3: Escape Room With Asyncio

|||
|---|---|
| Assigned | 2/13/2019 |
| Due | 2/20/2019 |
| Points | 25 |

## Overview

This is your first exercise in the class that is not building directly off the escape room. _BUT_, your escape room program (or programs) will still be _VERY_ helpful. In fact, you could still use them as a template.

But we'll come back to that. First, the goal of this lab is to build a very simple web server! Modern web servers have significant capabilities, but they are actually built on a simple protocol. We will only be implementing the most basic subset, but you will be able to use a browser to test your functionality!

Your web server needs to accept incoming data. Now, it will almost always be the case that an incoming HTTP request will come in a single data transmission. But just in case, you will need to make sure you have the full request before acting on it. How will you know if you have the full HTTP request?

HTTP is an text-based, line-oriented protocol. That means that each line differentiates a piece of data and a blank line marks the end of the HTTP request:

    line 1 \r\n
    line 2 \r\n
    ...
    line n \r\n
    \r\n

So, in your `data_received` methods, you should read data until you have a `\r\n\r\n`. If you don't have that, you need to end your processing and wait for a subsequent `data_received` call.

    def data_received(self, data):
        self.buffer += data
        if not self.has_full_packet(self.buffer):
            return

Now, once you have the entire request, you can start processing. HTTP requests' first line is the critical part. It has the "method", which is either GET, POST, and a few others. You only need to deal with GET. A typical GET line might look like this:

    GET /docs/index.html HTTP/1.1

This line has three parts: the method (GET), the URI parameter (/docs/index.html), and the version string (HTTP/1.1). Your HTTP server should verify that the method is GET. It can ignore version. The URI string indicates what data you need to send back.

Your server should be configurable with a "document root", a directory that represents the root directory for the server. Suppose that you set your document root as `/home/user/netsec/www_server/root`. Then, if your URI is `/somefile.html` you would look for `/home/user/netsec/www_server/root/somefile.html`. If the URI was `/a/b/c/somefile.html`, you would look for `/home/user/netsec/www_server/root/a/b/c/somefile.html`. If the file is found, you will send it back in an HTTP response. Otherwise, you'll send a 404 Not Found response instead. More on this in a minute.

What about the lines that come after? For now, you can _ignore_ them. But you _should_ record them and print them out. Each line will be a key-value pair separated by a comma. For example:

    Host: www.nowhere123.com
    Accept: image/gif, image/jpeg, */*
    Accept-Language: en-us
    Accept-Encoding: gzip, deflate
    User-Agent: Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1)

Although it will not be graded, you really should create a dictionary with these key-value pair mappings and do a little snooping around. What kind of data is your browser sending anyway?

Once again, you'll know when the request is finished by a blank line.

HTTP responses, the type of messages you send back, are a mix of a line-oriented protocol along with binary data of a fixed length. Here's an example.

    HTTP/1.1 200 OK
    Date: Sun, 18 Oct 2009 08:56:53 GMT
    Server: Apache/2.2.14 (Win32)
    Last-Modified: Sat, 20 Nov 2004 07:16:26 GMT
    Content-Length: 44
    Connection: close
    Content-Type: text/html

Your first line needs to read `HTTP/1.1` followed by one of two codes:

* 200 OK (if the URI was found)
* 404 Not Found (if the URI was NOT found)

After this first line, you need to report associated key-values. If the file is found, you need to report the following:

* Date - the current time as an ascii string
* Server - this is the type of server. For yours, report "NetSec Prototype Server 1.0"
* Last-Modified - this is the last time the file was modified. You can simply report the current time.
* Content-Length - this is the length of the file
* Connection - the value will always be `close`, which indicates to the client (browser) that you will not keep the connection open
* Content-Type - this is what type of file is requested as is often known as the MIME type. In real life, it could be `text/plain`, `text/html`, `application/octet-stream` and many others. We will only use HTML files for testing, so you can hard-code this to `text/html`.

If the file is not found, your response only needs the `Date` and `Server` fields.

If the file is found, once you've sent the header, there should be a blank line followed by the actual binary data of the file. It's important that you get `Content-Length` right, otherwise the browser won't know how much data to receive.

MORE COMING SOON
## Extra Credit

There will be a lot of extra credit for this lab

* Cookies - (coming soon)
* More Mime Types - (coming soon)
* coming soon

## Grading

Coming soon