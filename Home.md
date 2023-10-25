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

**Key encryption:**

The Client machines (Client-1 or client 2) and Admin machines are installed in
different VMs or same. 
All the machines are interconnected through a network
switch with different IP addresses.
The admin runs a program that generates
2048-bit RSA public and private keys for a Client that wants to communicate.
Admin generates 2048-bit RSA public and private keys for Client-1 and Client-
2.The private keys are distributed to client machines, and public keys are stored
in a structure in the admin machine. 
When Client-1 wants to send a message to
Client-2, it encrypts the messages with the public key of Client-2. Client-2
decrypts the message with its private key.

**Source code:**

```
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import rsa, padding
from cryptography.hazmat.backends import default_backend
# # Key Generation for Admin, Client-1, and Client-2
def generate_key_pair():
private_key = rsa.generate_private_key(
public_exponent=65537,
key_size=2048,
backend=default_backend()
)
public_key = private_key.public_key()
private_pem = private_key.private_bytes(
encoding=serialization.Encoding.PEM,
format=serialization.PrivateFormat.TraditionalOpenSSL,
encryption_algorithm=serialization.NoEncryption()
)
public_pem = public_key.public_bytes(
encoding=serialization.Encoding.PEM,
format=serialization.PublicFormat.SubjectPublicKeyInfo
)
return private_pem, public_pem, private_key, public_key
admin_private_key, admin_public_key, _, _ = generate_key_pair()
client1_private_key, client1_public_key, client1_private_key_obj, _ = generate_key_pair()
client2_private_key, client2_public_key, client2_private_key_obj, _ = generate_key_pair()
# Simulate storing public keys in Admin's structure
public_keys = {
'Client-1': serialization.load_pem_public_key(client1_public_key, backend=default_backend()),
'Client-2': serialization.load_pem_public_key(client2_public_key, backend=default_backend())
}
 # Client-1 sending a message to Client-2
message = "Hello , Sabarish this is a secure message."
message = message.encode('utf-8')
 # Client-1 encrypts the message with Client-2's public key
ciphertext = public_keys['Client-2'].encrypt(
message,
padding.OAEP(
mgf=padding.MGF1(algorithm=hashes.SHA256()),
algorithm=hashes.SHA256(),
label=None
)
)
Client-2 decrypts the message with its private key
decrypted_message = client2_private_key_obj.decrypt(
ciphertext,
padding.OAEP(
mgf=padding.MGF1(algorithm=hashes.SHA256()),
algorithm=hashes.SHA256(),
label=None
)
)
```

**Output:**



