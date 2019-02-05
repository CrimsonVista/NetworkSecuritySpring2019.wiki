# Exercise 2: Escape Room With Sockets

|||
|---|---|
| Assigned | 2/4/2019 |
| Due | 2/6/2019 |
| Points | 25 |

## Overview

This is a very simple assignment. You are going to take your Escape Room from the first assignment and make a client-server version. **You literally should not need to modify your original file at all.**

You are going to create two files. The first, a `escape_room_server.py` is a server that will use your existing escape room code to provide a server version. You will need to know how to use sockets and I recommend you get familiar with the documentation found [here](https://docs.python.org/3/library/socket.html).

The following is **pseudo-code**.

    from escape_room import EscapeRoom

    server_socket.listen(1)
    while True:
        conn, addr = server_socket.accept()
        
        # create an escape room
        # while the escape room status is locked
            # read the data from conn
            output = room.command(data.decode()) # encode converts from bytes to string
            # send the output.encode() to conn (encode converts from string to bytes)
       conn.close()

Again, this is pseudo-code. It does not have all the pieces. You could also chose to use `with` statements like those shown in the Python sample code if you know how to use them. But the entire server should be very, very short.

Note that the server imports from `escape_room`. This means `escape_room.py` needs to be in the same directory. You can do the sym-link trick as you saw in class, or copy from your git hub repo to a "deploy" directory.

The client is even simpler. It does not need to import from `escape_room` at all. Instead, it's a UI that simply receives user input, sends it over the socket, and reads the response.

## Grading

You should have the following files in your GitHub repository.

    <your_repository_root>/src/exercises/ex2/escape_room_server.py
    <your_repository_root>/src/exercises/ex2/escape_room_client.py

The grading breakdown is somewhat simplified.

* Correct server: 15
* Correct client: 10