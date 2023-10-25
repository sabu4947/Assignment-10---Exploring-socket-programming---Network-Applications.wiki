# **SOCKET PROGRAMMING ASSIGNMENT**

![image](https://github.com/sabu4947/Assignment-10---Exploring-socket-programming---Network-Applications/assets/54542719/10de0323-b167-4430-bdb9-c4926787b2df)

**PART 1:**

Construct an asynchronous communication (chat box session) between the clients Client-1 & Client-2.

I have used two scripts server.py to serve data by sending an invitation to the client and client.py to
receive data on acceptance of the invitation. After accepting the invitation, both the server and client
share messages mutually.

A server script performs a sequence of functions such as socket (), bind (), listen (), and accept () to
communicate with the client.

1. socket() – creates a socket using the address family, socket type and protocol
2. bind() – binds the socket to the given address (hostname, and port number pair)
3. listen() – enables a server to accept connections from the client(s)
4. accept() – waits and accepts connection requests from the client(s)

A client script performs socket(), and connect() to communicate with the server. The description
of each function used in the server script is given below:

5. Socket () – creates a socket using the address family, socket type and protocol.
6. Connect () – connects to a server socket at address.
