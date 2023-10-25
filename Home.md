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

**Server.py**

```
import time, socket, sys

print("\nWelcome to Chat Room\n")
print("Initializing....\n")
time.sleep(1)
s = socket.socket()
host = socket.gethostname()
ip = socket.gethostbyname(host)
port = 1234
s.bind((host, port))
print(host, "(", ip, ")\n")
name = input(str("Enter your name: "))
s.listen(1)
print("\nWaiting for incoming connections...\n")
conn, addr = s.accept()
print("Received connection from ", addr[0], "(", addr[1], ")\n")
s_name = conn.recv(1024)
s_name = s_name.decode()
print(s_name, "has connected to the chat room\nEnter [e] to exit the chat room\n")
conn.send(name.encode())

while True:
    message = input(str("Me : "))
    if message == "[e]":
        message = "Left the chat room!"
        conn.send(message.encode())
        print("\n")
        break
    conn.send(message.encode())
    message = conn.recv(1024)
    message = message.decode()
    print(s_name, ":", message)

conn.close()

```


**Client.py:**

```
import time, socket, sys

print("\nWelcome to Chat Room\n")
print("Initializing....\n")
time.sleep(1)
s = socket.socket()

shost = socket.gethostname()
ip = socket.gethostbyname(shost)
print(shost, "(", ip, ")\n")

host = input(str("Enter server address: "))
name = input(str("\nEnter your name: "))
port = 1234
print("\nTrying to connect to ", host, "(", port, ")\n")
time.sleep(1)
s.connect((host, port))
print("Connected...\n")
s.send(name.encode())
s_name = s.recv(1024)
s_name = s_name.decode()
print(s_name, "has joined the chat room\nEnter [e] to exit chat room\n")

while True:
    message = s.recv(1024)
    message = message.decode()
    print(s_name, ":", message)
    message = input(str("Me : "))
    
    if message == "[e]":
        message = "Left chat room!"
        s.send(message.encode())
        print("\n")
        break

    s.send(message.encode())



```

**Run a Wireshark/ TCPdump at the SPAN/Promiscuous network switch port and**
**identify the communication between the communicating entities (Admin, Client-1,**
**Client-2).**

![1](https://github.com/sabu4947/Assignment-10---Exploring-socket-programming---Network-Applications/assets/54542719/ff357e3d-071b-40f0-b393-688329c06d51)

![2](https://github.com/sabu4947/Assignment-10---Exploring-socket-programming---Network-Applications/assets/54542719/cd8ecc5b-de01-44fc-9e9f-5a46e54c2051)

![3](https://github.com/sabu4947/Assignment-10---Exploring-socket-programming---Network-Applications/assets/54542719/cde8d83c-05e3-4bd4-8eea-040fee6eca78)

The above screenshot depicts that client1 (sabarish) sends message to client2 (saba) port
number- 42548 message sent is “hii”.



