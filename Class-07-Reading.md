#Readings: Network Connectivity

Below you will find some reading materials and videos that support today’s topic and the upcoming lecture.

**Reading**
[SSH Protocol](https://www.ssh.com/ssh/protocol/)

What is the Secure Shell (SSH) Protocol?

-A secure way to remotely log into a computer from another computer.

What are the typical uses of the SSH protocol?

* For secure access for device users and automated actions/processes
* File transfers
* Remote commands
* Network infrastructure management 

How does the SSH protocol work?

- Using a client-server model, the client (a device) connects to the SSH server. The client (device) sends a request to the SSH server for information using a cryptographic method called _public key cryptography_; this verifies identity of the SSH server (i.e. that it is a SSH server). After that, the information is encrypted and hashed to protect the data packet that will be sent back to the client.

How is the data kept safe when transmitted between the SSH client and server?

-Two key pairs are used: _public key_ and _private key_; the public key is configured to be accepted by private keys by keys called _authorized keys_, and anyone who has a copy of the private key has access to the SSH server. 

For example, a private key would be the US government computer infrastructure, and the public key would be all ID cards issued to military troops and government workers so that they can perform work on computers or access certain buildings.


What is SFTP?

-

[What is RDP? And how to use it](https://www.comparitech.com/net-admin/what-is-rdp/)

What is Windows Remote Desktop Connection?
What is RDP?
What is the RDP port number?