# 5a_Create_Socket_for_HTTP_for_webpage_upload_and_download
## AIM :
To write a PYTHON program for socket for HTTP for web page upload and download
## Algorithm

1.Start the program.
<BR>
2.Get the frame size from the user
<BR>
3.To create the frame based on the user request.
<BR>
4.To send frames to server from the client side.
<BR>
5.If your frames reach the server it will send ACK signal to client otherwise it will send NACK signal to client.
<BR>
6.Stop the program
<BR>
## Program 
server.py
```import socket

s = socket.socket()
s.bind(('localhost', 8080))
s.listen(1)

print("Server is waiting for client...")

c, addr = s.accept()
print("Client connected")

request = c.recv(4096).decode()
print("Request received")
response = """HTTP/1.1 200 OK
Content-Type: text/html
<html>
<body>
<h1>Welcome to Computer Networks</h1>
<p>Webpage downloaded successfully!</p>
</body>
</html>
"""

c.send(response.encode())

print("Webpage sent successfully")

c.close()
s.close()
```
client.py
```
import socket

s = socket.socket()
s.connect(("localhost", 8080))

request = "GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n"

s.send(request.encode())

response = b""

while True:
    data = s.recv(4096)
    if not data:
        break
    response += data

print(response.decode(errors="replace"))

with open("webpage.html", "wb") as f:
    f.write(response)

print("Webpage downloaded successfully")

s.close()
import webbrowser
import os

webbrowser.open("file://" + os.path.abspath("webpage.html"))
```
## OUTPUT
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/90053e5a-16ef-4cfb-8f15-97236b1a57e6" />


<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/de175e95-1aec-49b4-b7a7-831d9cb092a0" />

## Result
Thus the socket for HTTP for web page upload and download created and Executed
