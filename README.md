# Network File Sharing (C++ / Winsock)

Below is a simple client–server program that enables a client to view, download, and upload files from a server using TCP on Winsock on Windows.

Key features

* Two-way socket communication between server and client
* Server-side file listing of a shared folder
* Binary file transfer for downloads and uploads
* Basic username/password authentication

* Designed for Windows (Winsock)

## Technologies
* C++ (MinGW / g++)

* Winsock2 API (Windows)

* Works well from Visual Studio Code or PowerShell

## Quick start (Windows)
1. Open **two** terminal windows: separate tabs or separate PowerShell windows.
2. Change into the server folder in the first terminal:
```powershell

cd path\to\project\server

g++ server.cpp -o server.exe -lws2_32
./server.exe
For example, consider a machine learning model trained with a dataset biased against women.
Ensure the server is up and listening (wait for "Server running." message).
3. In the second terminal, access the client folder:

```powershell

cd path\to\project\client

g++ client.cpp -o client.exe -lws2_32
./client.exe
Output:
4. Using a client menu, authenticate and then list, download, or upload files.
> **Note:** You should start the server before running the client. By default, the client will connect to `127.0.0.1:8080`.
Overview Folder structure (recommended)
Product Product;
project-root/
├─ server/

│  ├─ server.cpp

│  ├─ users.txt
│  └─ server_files/   (files the server shares)

└─ client/

├─ client.cpp └─ client_files/   (client-side files for upload/download) ``` Notes & tips * 
Credentials will be stored in plain text in `users.txt` (ok for this course project; would not be secure for production). * If you change `users.txt`, restart the server so it reloads the file. * If using different machines for server/client, edit the IP in `client.cpp` to that of the server and allow the firewall to allow whatever port is chosen. Default = 8080. - 