# **SOCKET PROGRAMMING ASSIGNMENT**

**WITHOUT RSA IMPLEMENTATION –**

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

![1](https://github.com/sabu4947/Assignment-10---Exploring-socket-programming---Network-Applications/assets/54542719/f3f70b5b-07f4-49a3-aa2b-63124736c82b)

![2](https://github.com/sabu4947/Assignment-10---Exploring-socket-programming---Network-Applications/assets/54542719/fe4641db-9cd6-4c6c-9e91-78ae4cad770b)

**Run a Wireshark/ TCPdump at the SPAN/Promiscuous network switch port and**
**identify the communication between the communicating entities (Admin, Client-1,**
**Client-2).**

![3](https://github.com/sabu4947/Assignment-10---Exploring-socket-programming---Network-Applications/assets/54542719/f6cf1553-ff3c-40b1-b9ed-b427f8c179f9)

The above screenshot depicts that client1 (Saba) sends message to client2 (Sabarish) port
number- 47750 message sent is “Hello”.

![4](https://github.com/sabu4947/Assignment-10---Exploring-socket-programming---Network-Applications/assets/54542719/0d3b769b-5e25-4ae7-8242-b19f65dc6465)

The above screenshot depicts that client2 (Sabarish) sends reply message to client1 (Saba) port
number- 1234 , the message sent is “Hi”.

## PART-2

**WITHOUT RSA IMPLEMENTATION –**

**Key encryption:**

The Client machines (Client-1 or client 2) and Admin machines are installed in different VMs or same. 

All the machines are interconnected through a network switch with different IP addresses.

The admin runs a program that generates 2048-bit RSA public and private keys for a Client that wants to communicate.Admin generates 2048-bit RSA public and private keys for Client-1 and Client-2.

The private keys are distributed to client machines, and public keys are stored in a structure in the admin machine. 

When Client-1 wants to send a message to Client-2, it encrypts the messages with the public key of Client-2. Client-2 decrypts the message with its private key.

**SERVER.PY**

```
import socket
import rsa

# generating the public key and the private key

public_key_server, private_key_server = rsa.newkeys(2048)

with open("public_server.pem", "wb") as f:
    f.write(public_key_server.save_pkcs1())

with open("private_server.pem", "wb") as f:
    f.write(private_key_server.save_pkcs1())

public_key_client, private_key_client = rsa.newkeys(2048)

with open("public_client.pem", "wb") as f:
    f.write(public_key_client.save_pkcs1())

with open("private_client.pem", "wb") as f:
    f.write(private_key_client.save_pkcs1())

# Create a socket
server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Define the server's IP address and port
host = '0.0.0.0'  # 0.0.0.0 binds to all available network interfaces
port = 12345

# Bind the socket to the address and port
server_socket.bind((host, port))

# Listen for incoming connections
server_socket.listen()

print(f"Server listening on {host}:{port}")

# Accept a connection from a client
client_socket, client_address = server_socket.accept()
print(f"Accepted connection from {client_address}")

while True:
    # Receive data from the client
    client_data = client_socket.recv(1024)
    with open("private_server.pem", "rb") as f:
        private_key_server = rsa.PrivateKey.load_pkcs1(f.read())
    plain_text = rsa.decrypt(client_data, private_key_server)
    if not client_data:
        break

    # Print the received data from the client
    print(f"Client: {plain_text.decode('utf-8')}")

    # Send a response to the client
    server_response = input("Server: ")
    srv_msg = server_response
    with open("public_client.pem", "rb") as f:
        public_key_client = rsa.PublicKey.load_pkcs1(f.read())
    msg_to_client = rsa.encrypt(server_response.encode('utf-8'),public_key_client)
    client_socket.send(msg_to_client)
    if srv_msg == 'exit':
        server_socket.close()
        exit()
# Close the client and server sockets
client_socket.close()
server_socket.close()

```

**CLIENT.PY**

```
import socket
import rsa
# public_key_client, private_key_client = rsa.newkeys(2048)

# with open("public_client.pem", "wb") as f:
#     f.write(public_key_client.save_pkcs1())

# with open("private_client.pem", "wb") as f:
#     f.write(private_key_client.save_pkcs1())

# Create a socket
client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Define the server's IP address and port
host = '127.0.0.1'  # Change this to the server's IP address
port = 12345

# Connect to the server
client_socket.connect((host, port))

while True:
    # Send a message to the server
    client_message = input("Client: ")
    msg = client_message
   
    with open("public_server.pem", "rb") as f:
        public_key_server_data = f.read()
        public_key_server = rsa.PublicKey.load_pkcs1(public_key_server_data)
    # encypting the message with public key
    message = rsa.encrypt(client_message.encode('utf-8'),public_key_server)
    client_socket.send(message)
    if msg == 'exit':
        exit()

    # Receive the response from the server
    with open("private_client.pem", "rb") as f:
        private_key_client_data = f.read()
        private_key_client = rsa.PrivateKey.load_pkcs1(private_key_client_data)
    server_response = client_socket.recv(1024)
    plain_text = rsa.decrypt(server_response,private_key_client)
    print(f"Server: {plain_text.decode('utf-8')}")

# Close the client socket
client_socket.close()

```

**SCREENSHOTS –**

**CLIENT **

![rsa client](https://github.com/sabu4947/Assignment-10---Exploring-socket-programming---Network-Applications/assets/54542719/9b028186-445d-4309-8816-3840f86b8d1c)

In the server we send a message called “ hi “

**SERVER**

![rsa server](https://github.com/sabu4947/Assignment-10---Exploring-socket-programming---Network-Applications/assets/54542719/ed320dc4-ef9c-43b9-9b80-2a734d8f7ff0)

Here we get the message from the client.

**WIRESHARK – **

![rsa pkt cpture](https://github.com/sabu4947/Assignment-10---Exploring-socket-programming---Network-Applications/assets/54542719/6634d7bf-9aaa-4d45-96a0-cd7e84e39a8a)

![enc wireshark pkt](https://github.com/sabu4947/Assignment-10---Exploring-socket-programming---Network-Applications/assets/54542719/98ed53e9-10f1-462c-8429-c01414871da3)

**SERVER**

1. RSA Key Generation:

The code generates RSA key pairs for the server and client, saving them to "public_server.pem," "private_server.pem," "public_client.pem," and "private_client.pem" files. These keys are used for encryption and decryption.

2. Socket Initialization:

It creates a socket using the **socket **module, binds it to the server's IP address (0.0.0.0 to bind to all available network interfaces) and port (**12345**), and sets it to listen for incoming connections.

3. Accepting a Client Connection:

The server accepts incoming client connections using **server_socket.accept()**. Once a connection is established, it displays the client's address.

4. Communication Loop:

Inside a loop, the server receives encrypted data from the client using **client_socket.recv(1024)** and decrypts it using the server's private key. The decrypted data is then displayed.

The server prompts the user for a response, encrypts the response using the client's public key, and sends it to the client using **client_socket.send()**.

**CLIENT**

1. RSA Key Loading:

The code is expected to load the client's private key from "private_client.pem" and the server's public key from "public_server.pem" using the **rsa** library. This is done to facilitate encryption and decryption.

2. Socket Initialization:

It creates a socket using the **socket** module and specifies the server's IP address (**127.0.0.1** in this case) and port (**12345**) to connect to the server.

3. Communication Loop:

Inside a loop, the client prompts the user for a message, encrypts the message using the server's public key, and sends it to the server using **client_socket.send().**

If the client sends the "exit" command, it exits the loop and closes the client socket.

The client receives encrypted responses from the server using **client_socket.recv(1024)**, decrypts them using the client's private key, and prints the decrypted messages.


