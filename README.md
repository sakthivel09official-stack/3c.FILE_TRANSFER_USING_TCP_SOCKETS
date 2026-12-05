# 3c.CREATION FOR FILE TRANSFER USING TCP SOCKETS
NAME:SAKTHIVEL B

REG NO:212225230240

## AIM
To write a python program for creating File Transfer using TCP Sockets Links
## ALGORITHM:
1. Import the necessary python modules.
2. Create a socket connection using socket module.
3. Send the message to write into the file to the client file.
4. Open the file and then send it to the client in byte format.
5. In the client side receive the file from server and then write the content into it.
## PROGRAM
CLIENT:
```
import socket

s = socket.socket()
s.connect(('localhost', 8000))

filename = input("Enter the filename: ")

s.send(filename.encode())

with open(filename, "rb") as f:
    while True:
        data = f.read(1024)
        if not data:
            break
        s.sendall(data)

s.shutdown(socket.SHUT_WR)

ack = s.recv(1024).decode()
print("Server:", ack)

s.close()
```
SERVER:
```
import socket

s = socket.socket()
s.bind(('localhost', 8000))
s.listen(1)

print("Server is waiting for connection...")

c, addr = s.accept()
print("Connected to:", addr)

filename = c.recv(1024).decode()

with open("received_" + filename, "wb") as f:
    while True:
        data = c.recv(1024)
        if not data:
            break
        f.write(data)

print("File received successfully")

c.send("File received successfully".encode())

c.close()
s.close()
```


## OUPUT
CLIENT:
<img width="1116" height="328" alt="Screenshot 2026-11-27 101050" src="https://github.com/user-attachments/assets/8ce32ad6-e00b-40ad-8064-85aca1a2a557" />

SERVER:
<img width="1103" height="326" alt="Screenshot 2026-11-27 101115" src="https://github.com/user-attachments/assets/eae13886-ca53-42c8-85d6-89d7162a5884" />



## RESULT
Thus, the python program for creating File Transfer using TCP Sockets Links was 
successfully created and executed.
