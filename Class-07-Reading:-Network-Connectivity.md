# Readings: Network Connectivity

Below you will find some reading materials and videos that support today’s topic and the upcoming lecture.

## **Reading**

[SSH Protocol](https://www.ssh.com/ssh/protocol/)

**What is the Secure Shell (SSH) Protocol?**

-A secure way to remotely log into a computer from another computer.

**What are the typical uses of the SSH protocol?**

* For secure access for device users and automated actions/processes
* File transfers
* Remote commands
* Network infrastructure management 

**How does the SSH protocol work?**

- Using a client-server model, the client (a device) connects to the SSH server. The client (device) sends a request to the SSH server for information using a cryptographic method called _public key cryptography_; this verifies identity of the SSH server (i.e. that it is a SSH server). After that, the information is encrypted and hashed to protect the data packet that will be sent back to the client (your device).

**How is the data kept safe when transmitted between the SSH client and server?**

-Two key pairs are used: _public key_ and _private key_; the public key is configured to be accepted by private keys called _authorized keys_, and anyone who has a copy of the private key has access to the SSH server. 

For example, a private key would be the US government computer infrastructure, and the public key would be all ID cards issued to military troops and government workers so that they can perform work on computers or access certain buildings.


**What is SFTP?**

-SFTP stands for "SSH File Transfer Protocol", which means that this file transfer method uses the SSH protocol to securely transfer files. This process works the same way as the public keys, except it's the files that are exchanged instead of permissions. This means that word, image, sound, etc. files that are sent are protected against manipulation and _man in the middle attacks_: attacks where hackers subvert encryption protocols to decrypt or gain control over data that is sent over the SSH protocol, giving them access to plain text passwords, computers, or public key infrastructure. 

[What is RDP? And how to use it](https://www.comparitech.com/net-admin/what-is-rdp/)

**What is Windows Remote Desktop Connection?**
-A tool that allows you to connect remotely to a PC/server over the internet or local network; allows full access to the device's software and tools.

**What is RDP?**

-Stands for "Remote Desktop Protocol"; allows remote users to see and control Windows on a device remotely, exactly as if you were using the PC/device itself.

**What is the RDP port number?**

-3389

### Things I want To Know More About