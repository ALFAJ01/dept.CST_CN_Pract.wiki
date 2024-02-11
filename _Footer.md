Server Side:
python
Copy code
import socket
import sys
Imports the necessary modules socket and sys for networking operations and system-specific parameters and functions.
python
Copy code
def get_byte_order():
    if sys.byteorder == 'little':
        return 'Little-endian'
    else:
        return 'Big-endian'
Defines a function get_byte_order() that determines the byte order of the system. It checks if the byte order is little-endian or big-endian and returns the result accordingly.
python
Copy code
def start_server():
Defines the start_server() function, which is the main function to start the server.
python
Copy code
    server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    server.bind(('localhost', 9990))
    server.listen(1)
    print("Server listening on port 9990")
Creates a socket object server and binds it to the address 'localhost' and port 9990. It then starts listening for incoming connections with a maximum backlog of 1. It prints a message indicating that the server is listening on port 9990.
python
Copy code
    while True:
        client_socket, client_addr = server.accept()
        print(f"Accepted connection from {client_addr}")
Enters a loop to continuously accept incoming connections. When a client connects, it accepts the connection, and client_socket becomes a new socket object representing the connection to the client, while client_addr is the address of the client.
python
Copy code
        byte_order = get_byte_order()
Calls the get_byte_order() function to determine the byte order of the server.
python
Copy code
        client_socket.send(byte_order.encode('utf-8'))
Sends the byte order information to the connected client after encoding it to UTF-8.
python
Copy code
        msg=client_socket.recv(1024)
Receives data from the client, with a maximum buffer size of 1024 bytes, and stores it in the variable msg.
python
Copy code
        if msg.decode("utf-8").lower()== "quit" or "exit":
            client_socket.close()
            print("Connection closed")
Checks if the received message from the client is "quit" or "exit". If so, it closes the connection with the client and prints a message indicating that the connection is closed.
python
Copy code
if __name__ == "__main__":
    start_server()
Checks if the script is being run as the main program, and if so, it calls the start_server() function to start the server.
Client Side:
python
Copy code
import socket
Imports the socket module for networking operations.
python
Copy code
def start_client():
Defines the start_client() function, which is the main function to start the client.
python
Copy code
    client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    client.connect(('localhost', 9990))
Creates a socket object client and connects it to the server running on the local machine (localhost) at port 9990.
python
Copy code
    byte_order = client.recv(1024).decode('utf-8')
Receives data from the server, with a maximum buffer size of 1024 bytes, and decodes it from UTF-8 encoding to get the byte order information of the server.
python
Copy code
    print(f"The byte order of the server is: {byte_order}")
Prints the byte order information received from the server.
python
Copy code
    command=input("For Exit Write quit /Exit :")
    client.sendall(command.encode("utf-8"))
Takes user input to exit the client. If the user inputs "quit" or "Exit", it sends this command to the server after encoding it to UTF-8.
python
Copy code
    if command == "quit":
        client.close()
        exit()
Checks if the user input is "quit". If so, it closes the connection with the server and exits the client program.
python
Copy code
if __name__ == "__main__":
    start_client()
Checks if the script is being run as the main program, and if so, it calls the start_client() function to start the client.



