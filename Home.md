
# **ASSIGNMENT 1 :** 
### Write the Server - Client Program For Broadcasting the Message By multiple Client throught the Server.
# **__Program Objectivity :__**
 * ####      This program creates a simple text-based chat server and client application. The server allows multiple clients to connect and chat with each other in real-time, broadcasting messages sent by any client to all connected users.
 # Abstract Approach:
 * #### The server uses sockets to listen for incoming client connections on a specific port.
* #### When a client connects, a new thread is created to handle its communication.
* #### The client thread welcomes the new user, prompts for a nickname, and then receives and broadcasts messages.
* #### Messages are prepended with the sender's nickname for identification.
* #### Clients can leave the chat by sending a "quit" or "exit" message.
# Algorithm For this Program :
*   ## Server :
     * #### Create a socket and bind it to a specific port.
     * #### Continuously listen for incoming connections.
     * #### __When a client connects:__
         * ##### Create a new thread to handle the client.
         * ##### Pass the client's socket and address to the thread.
         * ##### Start the thread.
     * #### __In the client handling thread:__
        * ##### Send a welcome message to the client.
        * ##### Receive the client's nickname.
        * ##### **Enter a loop:**
           * ##### Receive a message from the client.
           * ##### If the message is "quit" or "exit", broadcast a goodbye message and close the connection.
           * ##### Otherwise, prepend the sender's nickname and broadcast the message to all other connected clients.
            
     * #### **When a client disconnects:**
         * #### Remove the client's socket from the list of connected clients.
*   ## Client:
     * #### Create a socket and connect to the server's address and port.
     * #### Receive and print the welcome message sent by the server.
     * #### Enter the user's nickname and send it to the server.
     * #### Create two threads:
         * #### One for receiving messages from the server (using receive_messages).
         * #### One for sending messages to the server (using send_messages).
     * #### Start both threads.
     * #### Wait for the sending thread to finish (using send_thread.join()).
     * #### Close the client socket.
# **Required Modules and Libraries:**
* ## socket:
     * Provides functionalities for socket communication.
* ## Threading: 
    * Enables concurrent execution of client handling threads.
# CODE EXPAIN :
* **SERVER SIDE CODE :**
```{python}
import socket
import threading

def handle_client(client_socket, client_address):
    msg = """
                    Welcome Md's Broadcasting Message Platform
                                   o    o
                                 <   __   >"""
    client_socket.sendall(msg.encode("utf-8"))
    name = client_socket.recv(32).decode('utf-8')

    while True:
        data = client_socket.recv(1024)
        if data.decode("utf-8").lower() == "quit" or data.decode("utf-8").lower() == "exit":
             data=f"{name} Exit From the Chat Server ".encode("utf-8")
             broadcast(data, client_socket, name)
             break
        message = f"{name}: {data.decode('utf-8')}"
        print(message)
        broadcast(data, client_socket, name)

    print(f"Connection with {client_address} closed.")
    client_sockets.remove(client_socket)
    client_socket.close()

def broadcast(data, sender_socket, name):
    for client_socket in client_sockets:
        try:
            if client_socket == sender_socket:
                pass
                # msg = f"You: {data.decode('utf-8')}"
                # client_socket.sendall(msg.encode('utf-8'))
            else:
                message = f"{name}: {data.decode('utf-8')}"
                client_socket.sendall(message.encode('utf-8'))
        except:
            # Remove broken connections
            client_sockets.remove(client_socket)

host = 'localhost'
port = 5555

server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server_socket.bind((host, port))
server_socket.listen(5)

print(f"Server listening on {host}:{port}")

client_sockets = []

while True:
    client_socket, client_address = server_socket.accept()
    print(f"Accepted connection from {client_address}")
    client_sockets.append(client_socket)

    client_handler = threading.Thread(target=handle_client, args=(client_socket, client_address))
    client_handler.start()
 ```  
*   
    * These lines import the necessary modules for network communication and multithreading.
     ```{python}
     import socket
     import threading 
* 
    *    handle_client function is defined to handle each client's connection and communication.
     ```{python}
      def handle_client(client_socket, client_address)
* 
     *  A welcome message is defined and sent to the client upon connection.    
     ```{python}
    msg = """
          Welcome Md's Broadcasting Message Platform
                  o  o
                 <  __  >"""
    client_socket.sendall(msg.encode("utf-8"))
* 
    * The server receives the client's name.
    ```{python}
      name = client_socket.recv(32).decode('utf-8')
* 
     *  The server continuously receives data from the client until the connection is terminated.
    ```{python}
     while True:
        data = client_socket.recv(1024)
* 
    * If the received data is "quit" or "exit", the server broadcasts a message about the client exiting from the chat server and breaks out of the loop.
    ```{python}
    if data.decode("utf-8").lower() == "quit" or data.decode("utf-8").lower() == "exit":
       data=f"{name} Exit From the Chat Server ".encode("utf-8")
       broadcast(data, client_socket, name)
       break
* 
    * Otherwise, the server prints the received message along with the sender's name and broadcasts the message to all other connected clients
    ```{python}
     message = f"{name}: {data.decode('utf-8')}"
     print(message)
     broadcast(data, client_socket, name)
* 
    * After the client disconnects, the server removes the client's socket from the list of client sockets and closes the connection.
    ```{python}
     print(f"Connection with {client_address} closed.")
     client_sockets.remove(client_socket)
     client_socket.close()
* 
    * **broadcast** function is defined to send a message to all connected clients except the sender.
    ```{python}
    def broadcast(data, sender_socket, name):
*  
    * The function iterates over all client sockets, sending the message to each one except the sender. It also handles any exceptions and removes broken connections from the list of client sockets.
    ```{python}
    for client_socket in client_sockets:
        try:
          if client_socket == sender_socket:
            pass
          else:
            message = f"{name}: {data.decode('utf-8')}"
            client_socket.sendall(message.encode('utf-8'))
        except:
            client_sockets.remove(client_socket)
* 
    * The host and port for the server are defined, and a socket is created, bound to the host and port, and set to listen for incoming connections. An empty list client_sockets is initialized to keep track of connected clients.
     ```{python} 
     host = 'localhost'
     port = 5555
     server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
     server_socket.bind((host, port))
     server_socket.listen(5)
     print(f"Server listening on {host}:{port}")
     client_sockets = []
*  
    * The server enters an infinite loop to accept incoming connections. When a client connects, the server accepts the connection, prints a message about the connection, adds the client's socket to the list of client sockets, and starts a new thread to handle the client's communication.
     ```{python} 
     while True:
         client_socket, client_address = server_socket.accept()
         print(f"Accepted connection from {client_address}")
         client_sockets.append(client_socket)
         client_handler = threading.Thread(target=handle_client, args=(client_socket, client_address))
         client_handler.start()
* ## CLIENT SIDE CODE :
 ```{python} 
import socket
import threading

def receive_messages(sock):
    while True:
        try:
            data = sock.recv(1024)
            if not data:
                break
            print(data.decode('utf-8'))
        except:
            break

def send_messages(sock):
    while True:
        message = input()
        sock.sendall(message.encode('utf-8'))
        if message.lower() == "quit" or message.lower() == "exit":
            break

def main():
    host = 'localhost'
    port = 5555

    client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    client_socket.connect((host, port))

    welcome_msg = client_socket.recv(1024)
    print(welcome_msg.decode('utf-8'))

    name = input("Enter your name: ")
    client_socket.sendall(name.encode('utf-8'))

    receive_thread = threading.Thread(target=receive_messages, args=(client_socket,), daemon=True)
    send_thread = threading.Thread(target=send_messages, args=(client_socket,), daemon=True)

    receive_thread.start()
    send_thread.start()

    send_thread.join()  # Wait for the sending thread to finish

    client_socket.close()

if __name__ == "__main__":
    main()


 ```
*  Similar to the server-side code, the socket and threading modules are imported for socket programming and multi-threading support.
    ```{python} 
    import socket
    import threading
* 
    * **receive_messages** function is defined to continuously receive and print messages from the server.
    ```{python} 
    def receive_messages(sock):
* 
    * he function continuously receives data from the server and prints it. If an exception occurs (e.g., connection closed), the loop breaks.
     ```{python} 
    while True:
        try:
          data = sock.recv(1024)
          print(data.decode('utf-8'))
        except:
          break
* 
    * **send_messages** function is defined to continuously take input from the user and send it to the server.
     ```{python}
    def send_messages(sock):
* 
    * The function continuously takes input from the user, sends it to the server, and checks if the user wants to quit or exit the chat.
    ```{python}
    while True:
        message = input()
        sock.sendall(message.encode('utf-8'))
        if message.lower() == "quit" or message.lower() == "exit":
          break
* 
    * main function is defined as the entry point of the client-side code. 
    ```{python}
    def main():
* 
    * The client creates a socket and connects to the server. It receives and prints the welcome message from the server, then prompts the user to enter their name and sends it to the server.
    ```{python}
      host = 'localhost'
      port = 5555
      client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
      client_socket.connect((host, port))
      welcome_msg = client_socket.recv(1024)
      print(welcome_msg.decode('utf-8'))
      name = input("Enter your name: ")
      client_socket.sendall(name.encode('utf-8'))

*  
    * Two threads are created: one for receiving messages from the server (receive_thread) and one for sending messages to the server (send_thread). Both threads are started, and the main thread waits for the send_thread to finish before closing the client socket.
    ```{python}
      receive_thread = threading.Thread(target=receive_messages, args=(client_socket,), daemon=True)
      send_thread = threading.Thread(target=send_messages, args=(client_socket,), daemon=True)
      receive_thread.start()
      send_thread.start()
      send_thread.join() # Wait for the sending thread to finish
      client_socket.close()
*  
    * The main function is called when the script is executed as the main program. It initiates the client-side functionality.
    ```{python}
    if __name__ == "__main__":
       main()
# **Function Descriptions:**
  * ## Server-side:
       * #### handle_client:
          * Manages communication with a single connected client.
    * #### Sends a welcome message and receives the client's nickname.
    * #### Continuously receives messages from the client, broadcasts them to other clients, and handles exit requests.
    * #### Broadcast : 
       * Sends a message to all connected clients except the sender.
    * ## Client-side:
         * ### Receive_messages:
            * Runs in a separate thread to continuously receive and print messages sent by the server.
         * ### send_messages :
             * Runs in a separate thread to allow the user to input messages and send them to the server.
        * ### main :
             * Initializes the client socket, connects to the server, handles welcome messages, prompts for a nickname, and starts threads for receiving and sending messages
# RESULT _ OUTPUT : 
![RESULT](https://github.com/ALFAJ01/dept.CST_CN_Pract/blob/master/1.BroadcasetMessage/Screenshot_20240121_164139.png)

# **ASSIGNMENT 2:** 
### Demostrate the simple Server - Client Program For Display the Day , date and time to the client Display.
# **__Program Objectivity :__**
  * ####     Create a server-client application that provides date and time information upon user request.
  * #### The server listens for client connections, receives commands for date or time information, and sends back the corresponding response.
  * #### The client allows users to input commands to retrieve the desired information and displays the received responses.
 # Abstract Approach:
 * #### The server uses sockets to listen for client connections on a specific port.
 * #### Upon connection, the server welcomes the client and enters a loop:
    * Receives a command (day, date, time, quit/exit) from the client.
    * Processes the command:
         * If "day", format and send the current day of the week.
         * If "date", format and send the current date.
         * If "time", format and send the current time.
         * If "quit" or "exit", close the connection and break the loop.
         * For invalid commands, send an error message.
    * The client connects to the server, receives the welcome message, prompts for commands, sends them to the server, receives and displays the responses, and allows termination with "quit" or "exit".
# Algorithm For this Program :
*   ## Server :
     * #### Bind the server socket to the address and port.
     * #### Accept a new client connection.
     * #### Welcome the client.
     * #### Enter a loop:
         * Receive a command from the client.
         * If "quit" or "exit", close the connection and break the loop.
         * Process the command and send the appropriate response.

*   ## Client:
     * #### Create a client socket and connect to the server.
     * #### Receive and display the welcome message.
     * #### Enter a loop:
         * Prompt the user for a command.
         * Send the command to the server.
         * Receive and display the response.
         * If "quit" or "exit" entered, close the client socket and break the loop.

# **Required Modules and Libraries:**
* ## socket:
     * Provides functionalities for socket communication.
* ## datetime:
   * Offers tools for working with dates and times.
# CODE EXPAIN :
* **SERVER SIDE CODE :**
```{python}
import socket
from datetime import datetime
host="localhost"
port=9990
#Create a socket object from socket module
server_sock=socket.socket(socket.AF_INET,socket.SOCK_STREAM)
#Bind the server_sock object with host and port 
def bind_ser():
    try:
        server_sock.bind((host,port))
        server_sock.listen(1)
        print(f"Server is lisening on IP: {host} and Port : {port}")
    except socket.error as msg:
        print("Server socket Binding through an error" +str(msg)+"/n"+"Retrying ....")
        bind_ser()
def con_accept():
    clien,addr=server_sock.accept()
    print(f"Connection hasbeen establised with client ip {str(addr[0])} and port is {str(addr[1])}")
    send_response(clien)
def send_response(clien):
    wcmsg="Wellcome to the server"
    clien.sendall(wcmsg.encode("utf-8"))
    while True:
        command=clien.recv(1024).decode("utf-8")
        if command.lower()=="day":
            response=datetime.now().strftime("%A")
        elif command.lower()=="date":
            response=datetime.now().strftime("%y-%m-%d")
        elif command.lower()=="time":
            response=datetime.now().strftime("%H:%M:%S")
        elif  command.lower() == "quit" or command.lower() == "exit":
            clien.close()
            break
        else:
            response="You Entered an invalid Command"
        clien.sendall(response.encode("utf-8"))
bind_ser()
con_accept()

 ```  
*   
    * Import the necessary module socket for socket programming and datetime for getting current date and time.
    * Define the server's host and port.
    * Create a socket object server_sock using socket.socket().
    * Define a function bind_ser() to bind the server socket to the host and port and start listening for incoming connections. It retries if there's an error during binding.
     ```{python}
     import socket
     from datetime import datetime
     host = "localhost"
     port = 9990  
     # Create a socket object from socket module
     server_sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
     # Bind the server_sock object with host and port
     def bind_ser():
         try:
             server_sock.bind((host, port))
             server_sock.listen(1)
             print(f"Server is listening on IP: {host} and Port: {port}")
         except socket.error as msg:
             print("Server socket Binding threw an error" + str(msg) + "\n" + "Retrying ....")
             bind_ser()

* 
    *   Define a function con_accept() to accept incoming connections from clients. Upon connection, it sends a welcome message to the client and calls send_response(clien) to handle client requests.
    * Define a function send_response(clien) to handle client requests. It continuously receives commands from the client. Based on the command received, it prepares a response: current day, date, or time. If the command is "quit" or "exit", it closes the connection. Otherwise, it sends the response back to the client.
     ```{python}
    def con_accept():
    clien, addr = server_sock.accept()
    print(f"Connection has been established with client IP {str(addr[0])} and port is {str(addr[1])}")
    send_response(clien)
    def send_response(clien):
        wcmsg = "Welcome to the server"
        clien.sendall(wcmsg.encode("utf-8"))
        while True:
            command = clien.recv(1024).decode("utf-8")
            if command.lower() == "day":
                response = datetime.now().strftime("%A")
            elif command.lower() == "date":
                response = datetime.now().strftime("%y-%m-%d")
            elif command.lower() == "time":
                response = datetime.now().strftime("%H:%M:%S")
            elif command.lower() == "quit" or command.lower() == "exit":
                clien.close()
                break
            else:
            response = "You Entered an invalid Command"
            clien.sendall(response.encode("utf-8"))
    bind_ser()
    con_accept()
    
* ## CLIENT SIDE CODE :
 ```{python} 
import socket
host="localhost"
port=9990
clien_sock=socket.socket(socket.AF_INET,socket.SOCK_STREAM)

#Connect with the server
clien_sock.connect((host,port))
ser_response=clien_sock.recv(1024).decode("utf-8")
print(ser_response)
while  True:
    command=input("Enter the command for Day -> day |Date -> date |Time -> time and Exit -> quit or exit: ")
    clien_sock.sendall(command.encode("utf-8"))
    response=clien_sock.recv(1024).decode("utf-8")
    print(response)
    if  command.lower() == "quit" or command.lower() == "exit":
        clien_sock.close()
        break
 ```
 * 
    *  Import the socket module for socket programming.
    * Define the server's host and port.
    * Create a socket object clien_sock for the client using socket.socket().
    * Connect to the server using clien_sock.connect((host, port)) and receive and print the server's welcome message upon successful connection.
    ```{python} 
    import socket
    host = "localhost"
    port = 9990
    clien_sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    # Connect with the server
    clien_sock.connect((host, port))
    ser_response = clien_sock.recv(1024).decode("utf-8")
    print(ser_response)


* 
    * Enter a loop to continuously take input from the user.
    * Send the command to the server using clien_sock.sendall(command.encode("utf-8")) and receive the response from the server using response = clien_sock.recv(1024).decode("utf-8").
    * Print the response received from the server.
    * If the user enters "quit" or "exit", close the client socket using clien_sock.close() and break out of the loop.
    ```{python} 
    while True:
         command = input("Enter the command for Day -> day | Date -> date | Time -> time and Exit -> quit or exit: ")
         clien_sock.sendall(command.encode("utf-8"))
         response = clien_sock.recv(1024).decode("utf-8")
         print(response)
         if command.lower() == "quit" or command.lower() == "exit":
             clien_sock.close()
             break
# **Function Descriptions:**
  * ## Server-side:
     * **bind_ser():** 
        *  Binds the server socket to the specified address and port, handling errors gracefully.
     * **con_accept():**
        * Accepts a new client connection and passes the client socket to send_response.
     * **send_response(clien):**
         * Welcomes the client, enters a loop to receive commands, processes them, sends responses, and handles termination.
  * ## Client-side:
     * **Main program loop:**
       * Continuously prompts the user for commands, sends them to the server, displays received responses, and terminates the connection upon receiving "quit" or "exit" from the server.
        
# RESULT _ OUTPUT : 
![RESULT](https://github.com/ALFAJ01/dept.CST_CN_Pract/blob/master/2.Print_Datetime_in_Client_Display/Screenshot_20240122_101339.png)
# **ASSIGNMENT 3:** 
### Write the Server - Client Program For Where Client Ping the another host through the server whether the host is rechable or not.
# **__Program Objectivity :__**
 * ####      Create a server-client application that allows users to remotely ping hosts and view the results.
 * #### The server accepts client connections, receives host names to ping, executes the ping command, and sends back the results.
 * #### The client provides a user interface for entering host names and displaying the received ping results.

 # Abstract Approach:
 * #### The server listens for client connections on a designated port.
 * #### Upon connection, the server welcomes the client and enters a loop:
     * Receives a host name from the client.
     * Executes the appropriate ping command based on the operating system.
     * Sends the ping results back to the client.
 * #### The client connects to the server, receives the welcome message, prompts for host names, sends them to the server, receives and displays the ping results, and allows termination with "quit" or "exit".
# Algorithm For this Program :
*   ## Server :
     * #### Create a socket and bind it to a specific port.
     * #### Enter a loop:
         * Accept a new client connection.
         * Welcome the client.
         * Enter a loop:
             * Receive a host name from the client.
             * If "quit" or "exit", close the connection and break the loop.
             * Execute the ping command for the host.
             * Send the ping results to the client.
*   ## Client:
     * #### Create a client socket and connect to the server.
     * #### Receive and display the welcome message.
     * #### Enter a loop:
         * Prompt the user for a host name to ping or to quit.
         * Send the host name to the server.
         * Receive and display the ping results.
         * If "quit" or "exit" entered, close the client socket and break the loop.
# **Required Modules and Libraries:**
* ## socket:
     * Provides functionalities for socket communication.
* ## subprocess: 
     * Enables executing external commands (ping).
* ## platform: 
     * Detects the operating system for command adjustments.
# CODE EXPAIN :
* **SERVER SIDE CODE :**
```{python}
import socket
import subprocess
import platform

# Determine the Ping Command According to the platform OS
def ping_host(t_host):
    sys_os = platform.system()
    if sys_os.lower() == "windows":
        command = ["ping", "-n", "3", t_host]
    else:
        command = ["ping", "-c", "3", t_host]
    try:
        result = subprocess.check_output(command, stderr=subprocess.STDOUT, text=True)
        return result
    except subprocess.CalledProcessError as error:
        return f"Your entered command gives an {error.output}"

host = "localhost"
port = 9990

# Create a socket object from the socket module
server_sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Bind the server_sock object with host and port
def bind_ser():
    try:
        server_sock.bind((host, port))
        server_sock.listen(1)
        print(f"Server is listening on IP: {host} and Port: {port}")
    except socket.error as msg:
        print("Server socket binding through an error" + str(msg) + "\n" + "Retrying ....")
        bind_ser()

def con_accept():
    clien, addr = server_sock.accept()
    print(f"Connection has been established with client IP {str(addr[0])} and port is {str(addr[1])}")
    send_response(clien)

def send_response(clien):
    wcmsg = "Welcome to the server"
    clien.sendall(wcmsg.encode("utf-8"))
    while True:
        host_for_ping = clien.recv(1024).decode("utf-8")
        if host_for_ping.lower() == "quit" or host_for_ping.lower() == "exit":
            clien.close()
            break
        ping_result = ping_host(host_for_ping)
        clien.sendall(ping_result.encode("utf-8"))

bind_ser()
while True:
    con_accept()

 ```
*  Import necessary modules: socket for socket programming, subprocess for running shell commands, and platform for determining the operating system.
*  Define a function **ping_host(t_host)** to ping the specified host (t_host). This function determines the appropriate ping command based on the operating system. It executes the command and returns the result.
    ```{python} 
    import socket
    import subprocess
    import platform

    # Determine the Ping Command According to the platform OS
    def ping_host(t_host):
        sys_os = platform.system()
        if sys_os.lower() == "windows":
            command = ["ping", "-n", "3", t_host]
        else:
            command = ["ping", "-c", "3", t_host]
        try:
            result = subprocess.check_output(command, stderr=subprocess.STDOUT, text=True)
            return result
        except subprocess.CalledProcessError as error:
            return f"Your entered command gives an {error.output}"
    
* 
    * Define a function **bind_ser()** to bind the server socket to the host and port, and start listening for incoming connections. It retries if there's an error during binding.
    ```{python} 
    host = "localhost"
    port = 9990

    # Create a socket object from the socket module
    server_sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

    # Bind the server_sock object with host and port
    def bind_ser():
        try:
            server_sock.bind((host, port))
            server_sock.listen(1)
            print(f"Server is listening on IP: {host} and Port: {port}")
        except socket.error as msg:
            print("Server socket binding through an error" + str(msg) + "\n" + "Retrying ....")
            bind_ser()

* 
    * Define a function **con_accept()** to accept incoming connections from clients. Upon connection, it sends a welcome message to the client and calls send_response(clien) to handle client requests.
    * Define a function **send_response(clien)** to handle client requests. It continuously receives the host address from the client. If the client wants to quit, it closes the connection. Otherwise, it pings the specified host and sends the ping result back to the client.
     ```{python} 
    def con_accept():
       clien, addr = server_sock.accept()
       print(f"Connection has been established with client IP {str(addr[0])} and port is {str(addr[1])}")
       send_response(clien)

    def send_response(clien):
     wcmsg = "Welcome to the server"
     clien.sendall(wcmsg.encode("utf-8"))
     while True:
         host_for_ping = clien.recv(1024).decode("utf-8")
         if host_for_ping.lower() == "quit" or host_for_ping.lower() == "exit":
              clien.close()
               break
         ping_result = ping_host(host_for_ping)
           clien.sendall(ping_result.encode("utf-8"))
    
* 
    * Bind the server socket and start accepting client connections. The server continues to run and accept connections indefinitely.
     ```{python}
    bind_ser()
    while True:
        con_accept()
* ## CLIENT SIDE CODE :
 ```{python} 
import socket
host="localhost"
port=9990
clien_sock=socket.socket(socket.AF_INET,socket.SOCK_STREAM)

#Connect with the server
clien_sock.connect((host,port))
ser_response=clien_sock.recv(1024).decode("utf-8")
print(ser_response)
while  True:
    command=input("Enter the the address which you wnant to ping or for Exit -> quit or exit: ")
    clien_sock.sendall(command.encode("utf-8"))
    response=clien_sock.recv(1024).decode("utf-8")
    print(response)
    if  command.lower() == "quit" or command.lower() == "exit":
        clien_sock.close()
        break
 ```
*  Import the socket module for socket programming. Define the server's host and port, and create a socket object (clien_sock) for the client. Connect to the server and receive and print the server's welcome message upon successful connection.
    ```{python} 
   import socket
   host = "localhost"
   port = 9990
   clien_sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
   # Connect with the server
   clien_sock.connect((host, port))
   ser_response = clien_sock.recv(1024).decode("utf-8")
   print(ser_response)
   
* 
    * Enter a loop to continuously take input from the user. Send the host address to the server to ping it, and receive and print the ping result from the server. If the user enters "quit" or "exit", close the client socket and break out of the loop.
    ```{python} 
    while  True:
         command = input("Enter the address which you want to ping or for Exit -> quit or exit: ")
         clien_sock.sendall(command.encode("utf-8"))
         response = clien_sock.recv(1024).decode("utf-8")
         print(response)
         if  command.lower() == "quit" or command.lower() == "exit":
             clien_sock.close()
             break
# **Function Descriptions:**
  * ## Server-side:
       * **ping_host(t_host):**
          *  Executes the ping command for the specified host, captures the output, and handles potential errors.
       * **bind_ser():**
          * Binds the server socket to the specified address and port, handling errors gracefully.
       * **con_accept():**
          *  Accepts a new client connection and passes the client socket to send_response.
       * **send_response(clien):**
          * Welcomes the client, enters a loop to receive host names, executes pings, sends results, and handles termination.

* ## Client-side:
     * ### Main program loop:
        * Connects to the server, receives the welcome message, prompts the user for host names, sends them to the server, receives and displays the ping results, and terminates upon "quit" or "exit".

# RESULT _ OUTPUT : 
![RESULT](https://github.com/ALFAJ01/dept.CST_CN_Pract/blob/master/3.Ping_An_IP_Addres/Screenshot_20240122_101823.png)
# **ASSIGNMENT 4:** 
### Write the Server - Client Program For Where Client send mathemathical expression to the server and server send the result to the client.
# **__Program Objectivity :__**
 * #### Create a server-client application that allows multiple clients to connect and evaluate mathematical expressions.
 * #### The server handles client connections concurrently using threads for efficient communication.
 * #### Clients can send expressions to the server, receive the calculated results, and terminate connections at will.
 # Abstract Approach:
 * #### The server utilizes sockets and threading for concurrent client handling.
 * #### Upon connection, a new thread is created for each client to manage communication independently.
 * #### Client threads:
     * Welcome the client.
     * Enter a loop to receive expressions, evaluate them, and send back results.
     * Handle invalid expressions and client termination gracefully.
 * #### Clients connect to the server, receive the welcome message, enter expressions, receive results, and terminate with "quit" or "exit".
# Algorithm For this Program :
*   ## Server :
     * #### Bind the server socket to the address and port.
     * #### Start a thread to continuously accept new client connections (con_accept).
     * #### For each new client:
         * Welcome the client.
         * Create a new thread to handle the client's communication (send_response).
     * #### Enter a main loop (while True) to keep the server running.
*   ## Client:
     * #### Connect to the server.
     * #### Receive and display the welcome message.
     * #### Enter a loop:
         * Prompt the user for an expression.
         * Send the expression to the server.
         * Receive and display the response (result or error message).
         * If "quit" or "exit" entered, close the client socket and break the loop.
.
# **Required Modules and Libraries:**
* ## socket:
     * Provides functionalities for socket communication.
* ## Threading: 
    * Enables concurrent execution of client handling threads.
# CODE EXPAIN :
* **SERVER SIDE CODE :**
```{python}
import socket
import threading

host = "localhost"
port = 9990

server_sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
clients = []  
def bind_ser():
    try:
        server_sock.bind((host, port))
        server_sock.listen(100)
        print(f"Server is listening on IP: {host} and Port: {port}")
    except socket.error as msg:
        print("Server socket binding threw an error" + str(msg) + "\n" + "Retrying ....")
        bind_ser()

def con_accept():
    while True:
        client, addr = server_sock.accept()
        print(f"Connection has been established with client IP {str(addr[0])} and port is {str(addr[1])}")

        clients.append(client)
        client_thread = threading.Thread(target=send_response, args=(client,))
        client_thread.daemon = True
        client_thread.start()

def send_response(client):
    wcmsg = "Welcome to the server"
    client.sendall(wcmsg.encode("utf-8"))

    while True:
        command = client.recv(1024).decode("utf-8")
        if command.lower() in ["quit", "exit"]:
                client.sendall("Thank You .. See You soon !! ".encode("utf-8"))
                clients.remove(client)
                client.close()
                print(f"{client} Close the connection")
                break
        elif all(c.isdigit() or c in "+-*/()" for c in command):
            try:
                result = str(eval(command))
                client.sendall(result.encode("utf-8"))
            except Exception as e:
                print(f"Error handling client: {e}")
                clients.remove(client)
                break
        else:
            result="Please enter a valid expression or type 'quit' to exit."
            client.sendall(result.encode("utf-8"))
bind_ser()

accept_thread = threading.Thread(target=con_accept)
accept_thread.daemon = True
accept_thread.start()

while True:
    pass


 ```  
*   
    * Import the socket module for socket programming and threading module for handling multiple clients concurrently.
    * Define the server's host and port.
    * Create a socket object server_sock using socket.socket().

     ```{python}
     import socket
     import threading
     host = "localhost"
     port = 9990
     server_sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
     clients = []  

* 
    *    Define a function bind_ser() to bind the server socket to the host and port, and start listening for incoming connections. It retries if there's an error during binding.
     ```{python}
     def bind_ser():
        try:
            server_sock.bind((host, port))
            server_sock.listen(100)
            print(f"Server is listening on IP: {host} and Port: {port}")
        except socket.error as msg:
            print("Server socket binding threw an error" + str(msg) + "\n" + "Retrying ....")
            bind_ser()
 

* 
     *  Define a function con_accept() to accept incoming connections from clients. Upon connection, it prints the client's address and starts a new thread to handle the client using the send_response function.   
     ```{python}
     def con_accept():
        while True:
            client, addr = server_sock.accept()
            print(f"Connection has been established with client IP {str(addr[0])} and port is {str(addr[1])}")
    
            clients.append(client)
            client_thread = threading.Thread(target=send_response, args=(client,))
            client_thread.daemon = True
            client_thread.start()

* 
    * Define a function con_accept() to accept incoming connections from clients. It creates a new thread for each client connection and calls the send_response() function to handle client requests.
    ```{python}
     def con_accept():
     while True:
         client, addr = server_sock.accept()
         print(f"Connection has been established with client IP {str(addr[0])} and port is {str(addr[1])}")
         clients.append(client)
         client_thread = threading.Thread(target=send_response, args=(client,))
         client_thread.daemon = True
         client_thread.start()
 
* 
     *  Define a function send_response(client) to handle client requests. It sends a welcome message to the client upon connection.
     * It continuously receives commands from the client. If the command is "quit" or "exit", it closes the connection. If it's a valid mathematical expression, it evaluates and sends back the result. Otherwise, it sends an error message.
     * The server starts by binding to the host and port, then starts accepting connections in a separate thread.
    ```{python}
    def send_response(client):
      wcmsg = "Welcome to the server"
      client.sendall(wcmsg.encode("utf-8"))

      while True:
          command = client.recv(1024).decode("utf-8")
          if command.lower() in ["quit", "exit"]:
              client.sendall("Thank You .. See You soon !! ".encode("utf-8"))
              clients.remove(client)
            client.close()
              print(f"{client} Close the connection")
              break
          elif all(c.isdigit() or c in "+-*/()" for c in command):
              try:
                  result = str(eval(command))
                  client.sendall(result.encode("utf-8"))
              except Exception as e:
                  print(f"Error handling client: {e}")
                  clients.remove(client)
                  break
          else:
              result = "Please enter a valid expression or type 'quit' to exit."
              client.sendall(result.encode("utf-8"))

    bind_ser()
  
    accept_thread = threading.Thread(target=con_accept)
    accept_thread.daemon = True
    accept_thread.start()

    while True:
        pass




* ## CLIENT SIDE CODE :
 ```{python} 
import socket
host="localhost"
port=9990
clien_sock=socket.socket(socket.AF_INET,socket.SOCK_STREAM)

#Connect with the server
clien_sock.connect((host,port))
ser_response=clien_sock.recv(1024).decode("utf-8")
print(ser_response)
def send_expression():
    print("Enter the expression of Your Problem")
    print("""Example ==> 
       If You want to add x with Y and then subtraction z;
                 then Your Expression Should Be :
                                 x+y-z
                               and so On ..... 
        And For Exit Type -->quit or exit""")
    while  True:
        command=input("Enter Your Expression :")
        clien_sock.sendall(command.encode("utf-8"))
        response=clien_sock.recv(1024).decode("utf-8")
        if response.isdigit():
             result="Your Expression result is : "+ response
             print(result)
        elif  command.lower() == "quit" or command.lower() == "exit":
                clien_sock.close()
                break
        else:
             print(response)
send_expression()
 ```
*  Import the socket module for socket programming.
* Define the server's host and port.
* Create a socket object clien_sock for the client using socket.socket().
* Connect to the server using clien_sock.connect((host, port)) and receive and print the server's welcome message upon successful connection.
    ```{python} 
    import socket
    host = "localhost"
    port = 9990
    clien_sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    clien_sock.connect((host, port))
    ser_response = clien_sock.recv(1024).decode("utf-8")
    print(ser_response)

* 
    * Define a function send_expression() to take input from the user, send it to the server, and print the response. It also handles the exit condition when the user types "quit" or "exit".
    ```{python} 
    def send_expression():
         print("Enter the expression of Your Problem")
         print("""Example ==> 
            If You want to add x with Y and then subtraction z;
                      then Your Expression Should Be :
                                      x+y-z
                                    and so On ..... 
             And For Exit Type -->quit or exit""")
         while True:
             command = input("Enter Your Expression :")
             clien_sock.sendall(command.encode("utf-8"))
             response = clien_sock.recv(1024).decode("utf-8")
             if response.isdigit():
                 result = "Your Expression result is : " + response
                 print(result)
             elif command.lower() == "quit" or command.lower() == "exit":
                 clien_sock.close()
                 break
             else:
                 print(response)

     send_expression()

# **Function Descriptions:**
  * ## Server-side:
       * #### bind_ser(): 
         * Binds the server socket to the specified address and port, handling errors gracefully.
       * #### con_accept():
         *  Continuously accepts new client connections, adds them to a list, and creates threads to handle them.
       * #### 
         * send_response(client): Thread function for handling individual client communication.
* ## Client-side:
     * ### send_expression():
        *  Main program loop for client interaction, including expression input, sending, receiving results, and termination.
# RESULT _ OUTPUT : 
![RESULT](https://github.com/ALFAJ01/dept.CST_CN_Pract/blob/master/4.Simple_Calculator/Screenshot_20240122_101011.png)

# **ASSIGNMENT 5:** 
### Demostrate the simple Server - Client Program Form Where the client send to the server a set of number and server send it to the client the total sum of the send Number of every individual digit.
# **__Program Objectivity :__**
  * ####     This program creates a server-client application where the server calculates the sum of digits in a string sent by the client.
  * #### The server handles multiple clients concurrently using threads.
  * #### Clients can send strings of digits, receive the sum, and terminate the connection at will.
 # Abstract Approach:
 * #### The server uses sockets and threading for concurrent client handling.
 * #### Upon connection, a new thread is created for each client to manage communication independently.
 * #### Client threads:
     * Welcome the client.
     * Enter a loop to receive strings, calculate the sum of digits, and send back results.
     * Handle invalid input and client termination gracefully.
 * #### Clients connect to the server, receive the welcome message, enter digit strings, receive sums, and terminate with "quit" or "exit".
# Algorithm For this Program :
*   ## Server :
     * #### Bind the server socket to the address and port.
     * #### Start a thread to continuously accept new client connections (con_accept).
     * #### For each new client:
         * Welcome the client.
         * Create a new thread to handle the client's communication (send_response).
     * #### Enter a main loop (while True) to keep the server running.
*   ## Client:
     * #### Connect to the server.
     * #### Receive and display the welcome message.
     * #### Enter a loop:
         * Prompt the user for a string of digits.
         * Send the string to the server.
         * Receive and display the response (sum or error message).
         * If "quit" or "exit" entered, close the client socket and break the loop.

# **Required Modules and Libraries:**
* ## socket:
     * Provides functionalities for socket communication.
* ## threading: 
     * Enables the creation and management of threads for concurrent tasks.

# CODE EXPAIN :
* **SERVER SIDE CODE :**
```{python}
import socket
import threading

host = "localhost"
port = 9990

server_sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
clients = []  
def bind_ser():
    try:
        server_sock.bind((host, port))
        server_sock.listen(100)
        print(f"Server is listening on IP: {host} and Port: {port}")
    except socket.error as msg:
        print("Server socket binding threw an error" + str(msg) + "\n" + "Retrying ....")
        bind_ser()

def con_accept():
    while True:
        client, addr = server_sock.accept()
        print(f"Connection has been established with client IP {str(addr[0])} and port is {str(addr[1])}")

        clients.append(client)
        client_thread = threading.Thread(target=send_response, args=(client,))
        client_thread.daemon = True
        client_thread.start()

def send_response(client):
    wcmsg = "Welcome to the server"
    client.sendall(wcmsg.encode("utf-8"))

    while True:
        command = client.recv(1024).decode("utf-8")
        if command.lower() in ["quit", "exit"]:
                client.sendall("Thank You .. See You soon !! ".encode("utf-8"))
                clients.remove(client)
                client.close()
                print(f"{client} Close the connection")
                break
        elif all(c.isdigit() for c in command):
            try:
                result=sum(int(c) for c in command)
                client.sendall(str(result).encode("utf-8"))
            except Exception as e:
                print(f"Error handling client: {e}")
                clients.remove(client)
                break
        else:
            result="Please enter a valid String of Digits or type 'quit' to exit."
            client.sendall(result.encode("utf-8"))
bind_ser()

accept_thread = threading.Thread(target=con_accept)
accept_thread.daemon = True
accept_thread.start()

while True:
    pass

 ```  
*   
    * The server initializes a socket using socket.socket() with IPv4 addressing and TCP protocol.
    * It defines the host and port to bind the server socket.
    * A function bind_ser() is defined to bind the server socket to the host and port, and start listening for incoming connections. It handles errors that may occur during socket binding.

     ```{python}
     import socket
     import threading
     host = "localhost"
     port = 9990
     server_sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
     clients = []  
     def bind_ser():
         try:
             server_sock.bind((host, port))
             server_sock.listen(100)
             print(f"Server is listening on IP: {host} and Port: {port}")
         except socket.error as msg:
             print("Server socket binding threw an error" + str(msg) + "\n" + "Retrying ....")
             bind_ser()
     
     
* 
    *  **con_accept()** is a function that continuously accepts incoming connections from clients.
    * Upon accepting a connection, it prints the client's IP address and port, adds the client socket to the list of clients, and starts a new thread to handle the client using the send_response function.
     ```{python}
    def con_accept():
        while True:
            client, addr = server_sock.accept()
            print(f"Connection has been established with client IP {str(addr[0])} and port is {str(addr[1])}")
            clients.append(client)
            client_thread = threading.Thread(target=send_response, args=(client,))
            client_thread.daemon = True
            client_thread.start()
    
* 
    *   **send_response(client)** is a function that handles client requests.
    * It sends a welcome message to the client upon connection.
    * It continuously receives commands from the client. If the command is "quit" or "exit", it closes the connection. If it consists only of digits, it calculates the sum and sends it back. Otherwise, it sends an error message.
    * The server starts by binding to the host and port, then starts accepting connections in a separate thread.
     ```{python}
    def send_response(client):
        wcmsg = "Welcome to the server"
        client.sendall(wcmsg.encode("utf-8"))

        while True:
            command = client.recv(1024).decode("utf-8")
            if command.lower() in ["quit", "exit"]:
                client.sendall("Thank You .. See You soon !! ".encode("utf-8"))
                clients.remove(client)
                client.close()
                print(f"{client} Close the connection")
                break
            elif all(c.isdigit() for c in command):
                try:
                    result = sum(int(c) for c in command)
                    client.sendall(str(result).encode("utf-8"))
                except Exception as e:
                    print(f"Error handling client: {e}")
                    clients.remove(client)
                    break
            else:
                result = "Please enter a valid String of Digits or type 'quit' to exit."
                client.sendall(result.encode("utf-8"))

* ## CLIENT SIDE CODE :
 ```{python}  
import socket
host="localhost"
port=9990
clien_sock=socket.socket(socket.AF_INET,socket.SOCK_STREAM)

#Connect with the server
clien_sock.connect((host,port))
ser_response=clien_sock.recv(1024).decode("utf-8")
print(ser_response)
def send_expression():
    print("For Exit ==>quit or exit")
    while  True:
        command=input("Enter Your Strings of Digits : ")
        clien_sock.sendall(command.encode("utf-8"))
        response=clien_sock.recv(1024).decode("utf-8")
        if response.isdigit():
             result="Your Strings All Didgit Sum is : "+ response
             print(result)
        elif  command.lower() == "quit" or command.lower() == "exit":
                clien_sock.close()
                break
        else:
             print(response)
send_expression()
 ```
 * 
    *  The client initializes a socket using socket.socket() with IPv4 addressing and TCP protocol.
    * It defines the server's host and port to connect to.
    * It connects to the server using clien_sock.connect((host, port)) and receives and prints the server's welcome message upon successful connection.
    ```{python} 
    import socket
    host = "localhost"
    port = 9990
    clien_sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    # Connect with the server
    clien_sock.connect((host, port))
    ser_response = clien_sock.recv(1024).decode("utf-8")
    print(ser_response)




* 
    * It defines a function send_expression() to take input from the user, send it to the server, and print the response.
    * It continuously prompts the user to enter a string of digits.
    * If the response from the server is a digit, it prints the sum of the digits. If the command is "quit" or "exit", it closes the connection. Otherwise, it prints the server's response.
    ```{python} 
    def send_expression():
        print("For Exit ==> quit or exit")
        while True:
            command = input("Enter Your Strings of Digits : ")
            clien_sock.sendall(command.encode("utf-8"))
            response = clien_sock.recv(1024).decode("utf-8")
            if response.isdigit():
                result = "Your Strings All Digit Sum is : " + response
                print(result)
            elif command.lower() == "quit" or command.lower() == "exit":
                clien_sock.close()
                break
            else:
                print(response)
    send_expression()

# **Function Descriptions:**
  * ## Server-side:
     * **bind_ser():**
        *  Binds the server socket to the specified address and port, handling errors gracefully.
     * **con_accept():** 
         * Continuously accepts new client connections, adds them to a list, and creates threads to handle them.
     * **send_response(client):** 
         * Thread function for handling individual client communication.
  * ## Client-side:
     * **send_expression():**
         *  Main program loop for client interaction, including string input, sending, receiving results, and termination.
# RESULT _ OUTPUT : 
![RESULT](https://github.com/ALFAJ01/dept.CST_CN_Pract/blob/master/5.SumOfDigit/Screenshot_20240122_100451.png)
# **ASSIGNMENT 6:** 
### Write the Server - Client Program For Where Client send group of string and server counting the Character and send it to the client .
# **__Program Objectivity :__**
 * ####      The server functionality to analyze and count the occurrences of digits, uppercase and lowercase letters, spaces, and special characters in messages sent by clients and send it to the client.
 # Abstract Approach:
 * #### The server uses sockets to listen for incoming client connections on a specific port.
* #### When a client connects, a new thread is created to handle its communication.
* #### Clients send messages to the server, which analyzes them for character types and also count the total character.
* #### The server sends back a detailed breakdown of character counts to the client.
* #### Clients can leave or disconnect from server by sending a "quit" or "exit" message.
# Algorithm For this Program :
*   ## Server :
     * #### Create a socket and bind it to a specific port.
     * #### Continuously listen for incoming connections.
     * #### __In the connection acceptance thread:__
         * ##### Accept a new client connection.
         * ##### Add the client's socket to the client list.
         * ##### Create a new thread for handling messages from this client.
     * #### __In the message handling thread:__
        * ##### Send a welcome message to the client.
        * ##### Continuously receive messages from the client.
        * ##### Analyze the message to count digits, letters (uppercase and lowercase), spaces, and special characters.
        * ##### Construct a response string with the detailed character breakdown.
        * #####  Send the response to the client.
        * ##### If the message is "quit" or "exit", broadcast a goodbye message and close the connection.
*   ## Client:
     * #### Create a socket and connect to the server's address and port.
     * #### Receive and print the welcome message sent by the server.
     * #### Start a thread for sending messages to the server.
     * #### In the message sending thread:
         * #### Continuously prompt the user for input.
         * #### end the entered message to the server.
         * #### Receive and display the server's response with the character analysis.
     * #### Check if the user entered "quit" or "exit".
     * #### If user wants to exit, close the client socket and terminate the program.
     * #### Close the client socket.
# **Required Modules and Libraries:**
* ## socket:
     * Provides functionalities for socket communication.
* ## Threading: 
    * Enables concurrent execution of client handling threads.
* ## string: 
     *  Offers character classification functions.
# CODE EXPAIN :
* **SERVER SIDE CODE :**
```{python}
import socket
import threading
import string 
host = "localhost"
port = 9990

server_sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
clients = []  
def bind_ser():
    try:
        server_sock.bind((host, port))
        server_sock.listen(100)
        print(f"Server is listening on IP: {host} and Port: {port}")
    except socket.error as msg:
        print("Server socket binding threw an error" + str(msg) + "\n" + "Retrying ....")
        bind_ser()

def con_accept():
    while True:
        client, addr = server_sock.accept()
        print(f"Connection has been established with client IP {str(addr[0])} and port is {str(addr[1])}")

        clients.append(client)
        client_thread = threading.Thread(target=send_response, args=(client,))
        client_thread.daemon = True
        client_thread.start()

def send_response(client):
    wcmsg = "Welcome to the server"
    client.sendall(wcmsg.encode("utf-8"))

    while True:
        Digit=0
        lowlet=0
        uplet=0
        special=0
        spac=0
        command = client.recv(1024).decode("utf-8")
        if command.lower() in ["quit", "exit"]:
                client.sendall("Thank You .. See You soon !! ".encode("utf-8"))
                clients.remove(client)
                client.close()
                print(f"{client} Close the connection")
                break
        for c in command:               
                if c.isdigit():
                     Digit+=1
                elif c.islower():
                     lowlet+=1
                elif c.isupper():
                     uplet+=1
                elif c==" ":
                     spac+=1
                else :
                    special+=1 
        totalcharacter=Digit+lowlet+uplet+special
        result=f" String Have total {totalcharacter} and Have Digit: {Digit} , Uppercase letter: {uplet},Lowercase letter :{lowlet}, Special Character :{special} and space: {spac} "
        client.sendall(result.encode("utf-8"))

bind_ser()

accept_thread = threading.Thread(target=con_accept)
accept_thread.daemon = True
accept_thread.start()

while True:
    pass


 ```  
*   
    * Import necessary modules: socket for socket programming, threading for multi-threading support, and string for string operations.
     ```{python}
     import socket
     import threading 
     import string 
* 
    *    Define the server's host and port. Create a socket object (server_sock) for the server and initialize an empty list clients to keep track of connected clients.
     ```{python}
     host = "localhost"
     port = 9990
     server_sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
     clients = []  

* 
     *  Define a function bind_ser() to bind the server socket to the host and port, and start listening for incoming connections. It retries if there's an error during binding.    
     ```{python}
     def bind_ser():
     try:
         server_sock.bind((host, port))
         server_sock.listen(100)
         print(f"Server is listening on IP: {host} and Port: {port}")
     except socket.error as msg:
         print("Server socket binding threw an error" + str(msg) + "\n" + "Retrying ....")
         bind_ser()

* 
    * Define a function con_accept() to accept incoming connections from clients. It creates a new thread for each client connection and calls the send_response() function to handle client requests.
    ```{python}
     def con_accept():
     while True:
         client, addr = server_sock.accept()
         print(f"Connection has been established with client IP {str(addr[0])} and port is {str(addr[1])}")
         clients.append(client)
         client_thread = threading.Thread(target=send_response, args=(client,))
         client_thread.daemon = True
         client_thread.start()
 
* 
     *  Define a function send_response(client) to handle client requests. It sends a welcome message to the client upon connection and continuously receives commands from the client. If the command is "quit" or "exit", it closes the connection with the client.
    ```{python}
    def send_response(client):
    wcmsg = "Welcome to the server"
    client.sendall(wcmsg.encode("utf-8"))

    while True:
        Digit=0
        lowlet=0
        uplet=0
        special=0
        spac=0
        command = client.recv(1024).decode("utf-8")
        if command.lower() in ["quit", "exit"]:
                client.sendall("Thank You .. See You soon !! ".encode("utf-8"))
                clients.remove(client)
                client.close()
                print(f"{client} Close the connection")
                break

* 
    * The function then analyzes the received command to count the number of digits, lowercase letters, uppercase letters, special characters, and spaces in the string. It sends the result back to the client.
    ```{python}
            for c in command:               
                if c.isdigit():
                     Digit+=1
                elif c.islower():
                     lowlet+=1
                elif c.isupper():
                     uplet+=1
                elif c==" ":
                     spac+=1
                else :
                    special+=1 
        totalcharacter=Digit+lowlet+uplet+special
        result=f" String Have total {totalcharacter} and Have Digit: {Digit} , Uppercase letter: {uplet},Lowercase letter :{lowlet}, Special Character :{special} and space: {spac} "
        client.sendall(result.encode("utf-8"))

* 
    * Bind the server socket, start accepting client connections in a separate thread, and keep the main thread running indefinitely.

    ```{python}
     bind_ser()

     accept_thread = threading.Thread(target=con_accept)
     accept_thread.daemon = True
     accept_thread.start()

     while True:
         pass

* ## CLIENT SIDE CODE :
 ```{python} 
import socket

host = "localhost"
port = 9990
clien_sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

try:
    clien_sock.connect((host, port))
    ser_response = clien_sock.recv(1024).decode("utf-8")
    print(ser_response)
    def send_expression():
        print("For Exit ==> quit or exit")
        while True:
            command = input("Enter Your Strings For Character Counting: ")
            clien_sock.sendall(command.encode("utf-8"))   
            response = clien_sock.recv(1024).decode("utf-8")            
            if command.lower() == "quit" or command.lower() == "exit":
                print(response)
                break
            else :
                result = str(command) + response
                print(result)
    send_expression()
except Exception as e:
    print(f"An error occurred: {e}")
finally:
     
    clien_sock.close()
 ```
*  Similar to the server-side code, the socket is imported for socket programming.
    ```{python} 
    import socket
* 
    * Define the server's host and port, and create a socket object (clien_sock) for the client.
    ```{python} 
    host = "localhost"
    port = 9990
    clien_sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
* 
    * Attempt to connect to the server. Receive and print the server's welcome message upon successful connection.
     ```{python} 
    try:
        clien_sock.connect((host, port))
        ser_response = clien_sock.recv(1024).decode("utf-8")
        print(ser_response)

* 
    * Define a function send_expression() to continuously take input from the user, send it to the server, and receive and print the server's response. If the user enters "quit" or "exit", the function exits.
     ```{python}
    def send_expression():
        print("For Exit ==> quit or exit")
        while True:
            command = input("Enter Your Strings For Character Counting: ")
            clien_sock.sendall(command.encode("utf-8"))   
            response = clien_sock.recv(1024).decode("utf-8")            
            if command.lower() == "quit" or command.lower() == "exit":
                print(response)
                break
            else :
                result = str(command) + response
                print(result)
    send_expression()

* 
    * THandle any exceptions that may occur during the connection process. Finally, close the client socket.
    ```{python}
    except Exception as e:
      print(f"An error occurred: {e}")
    finally:
        clien_sock.close()
# **Function Descriptions:**
  * ## Server-side:
       * #### bind_ser: 
          *  Binds the server socket to the specified address and port, handling errors gracefully.
    * #### con_accept: 
       * Continuously listens for new connections, accepts them, adds them to the client list, and creates threads for message handling.
    * #### send_response: 
       * Welcomes new clients, analyzes their messages, counts character types, and sends detailed feedback.
* ## Client-side:
     * ### send_expression: 
         * Continuously prompts the user for messages, sends them to the server, and displays received responses.
# RESULT _ OUTPUT : 
 ![RESULT](https://github.com/ALFAJ01/dept.CST_CN_Pract/blob/master/6.CountCharacter/Screenshot_20240122_103148.png)
# **ASSIGNMENT 7:** 
### Demostrate the simple Server - Client Program For handaling the multiple client.
# **__Program Objectivity :__**
 * ####      Create a server-client application for handle multiple client by simple providing the simple server - client interface like day, date and time information upon user request.
 * #### The server listens for client connections and responds to commands to obtain the current day, date, or time.
 * #### The client allows users to input specific commands to retrieve the desired information and displays the received responses.
 # Abstract Approach:
 * #### The server uses sockets to listen for incoming client connections on a specific port.
 * #### When a client connects, a new thread is created to handle multiple client communication.
 * #### Clients send commands (day, date, time) to the server, which processes them and sends back the corresponding information.
 * #### Commands like "quit" or "exit" terminate the connection.
# Algorithm For this Program :
*   ## Server :
     * #### Bind the server socket to the address and port.
     * #### Start a thread for accepting client connections.
     * #### In the connection acceptance thread:
         * Accept a new client connection.
         * Add the client's socket to the client list.
         * Create a new thread for handling messages from this client.
     * #### **In the message handling thread:**
         * #### Send a welcome message to the client.
         * #### Continuously receive commands from the client.
         * #### Process the command:
             * If "day", format and send the current day of the week.
             * If "date", format and send the current date.
             * If "time", format and send the current time.
             * If "quit" or "exit", close the connection and remove the client.
             * For invalid commands, send an error message.
         * #### Send the response to the client.
*   ## Client:
     * #### Create a socket and connect to the server's address and port.
     * #### Receive and print the welcome message sent by the server.
     * #### Enter a loop:
         * Prompt the user for a command (day, date, time, or quit/exit).
         * Send the command to the server.
         * Receive and display the server's response.
         * Check if the command was "quit" or "exit".
     * #### If user wants to exit, close the client socket and terminate the program.

# **Required Modules and Libraries:**
* ## socket:
     * Provides functionalities for socket communication.
* ## Threading: 
    * Enables concurrent execution of multiple client handling threads.
* ## datetime:
   * Offers tools for working with dates and times.
# CODE EXPAIN :
* **SERVER SIDE CODE :**
```{python}
import socket
from datetime import datetime
import threading
import os

host = "localhost"
port = 9990

server_sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
clients = []  # List to keep track of connected clients

def bind_ser():
    try:
        server_sock.bind((host, port))
        server_sock.listen(100)
        print(f"Server is listening on IP: {host} and Port: {port}")
    except socket.error as msg:
        print("Server socket binding threw an error" + str(msg) + "\n" + "Retrying ....")
        bind_ser()

def con_accept():
    while True:
        client, addr = server_sock.accept()
        print(f"Connection has been established with client IP {str(addr[0])} and port is {str(addr[1])}")

        clients.append(client)
        client_thread = threading.Thread(target=send_response, args=(client,))
        client_thread.daemon = True
        client_thread.start()

def send_response(client):
    wcmsg = "Welcome to the server"
    client.sendall(wcmsg.encode("utf-8"))

    while True:
        try:
            command = client.recv(1024).decode("utf-8")

            if command.lower() == "day":
                response = datetime.now().strftime("%A")
            elif command.lower() == "date":
                response = datetime.now().strftime("%y-%m-%d")
            elif command.lower() == "time":
                response = datetime.now().strftime("%H:%M:%S")
            elif command.lower() == "quit" or command.lower() == "exit":
                client.close()
                clients.remove(client)
                break
            else:
                response = "You entered an invalid command"

            client.sendall(response.encode("utf-8"))
        except Exception as e:
            print(f"Error handling client: {e}")
            clients.remove(client)
            break

bind_ser()

con_accept()

 ```  
*   
    * Import necessary modules: socket for socket programming, datetime for getting current date and time, threading for multi-threading support, and os for operating system related functions.
     ```{python}
     import socket
     from datetime import datetime
     import threading
     import os
     host = "localhost"
     port = 9990
     server_sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
     clients = []  # List to keep track of connected clients
* 
    *    Define a function bind_ser() to bind the server socket to the host and port, and start listening for incoming connections. It retries if there's an error during binding.
     ```{python}
    def bind_ser():
        try:
            server_sock.bind((host, port))
            server_sock.listen(100)
            print(f"Server is listening on IP: {host} and Port: {port}")
        except socket.error as msg:
            print("Server socket binding threw an error" + str(msg) + "\n" + "Retrying ....")
            bind_ser()

* 
     *  Define a function con_accept() to accept incoming connections from clients. It creates a new thread for each client connection and calls the send_response() function to handle client requests..    
     ```{python}
    def con_accept():
         while True:
             client, addr = server_sock.accept()
             print(f"Connection has been established with client IP {str(addr[0])} and port is {str(addr[1])}")
             clients.append(client)
             client_thread = threading.Thread(target=send_response, args=(client,))
             client_thread.daemon = True
             client_thread.start()
* 
    * Define a function send_response(client) to handle client requests. It sends a welcome message to the client upon connection and continuously receives commands from the client. Based on the command received, it sends back the current day, date, or time, or closes the connection if the command is "quit" or "exit".
    ```{python}
    def send_response(client):
         wcmsg = "Welcome to the server"
         client.sendall(wcmsg.encode("utf-8"))
     
         while True:
             try:
                 command = client.recv(1024).decode("utf-8")
     
                 if command.lower() == "day":
                     response = datetime.now().strftime("%A")
                 elif command.lower() == "date":
                     response = datetime.now().strftime("%y-%m-%d")
                 elif command.lower() == "time":
                     response = datetime.now().strftime("%H:%M:%S")
                 elif command.lower() == "quit" or command.lower() == "exit":
                     client.close()
                     clients.remove(client)
                     break
                 else:
                     response = "You entered an invalid command"
     
                 client.sendall(response.encode("utf-8"))
             except Exception as e:
                 print(f"Error handling client: {e}")
                 clients.remove(client)
                 break

* 
     *  Bind the server socket and start accepting client connections. The server continues to run and accept connections indefinitely.
    ```{python}
     bind_ser()
     con_accept()

* ## CLIENT SIDE CODE :
 ```{python} 
import socket
host="localhost"
port=9990
clien_sock=socket.socket(socket.AF_INET,socket.SOCK_STREAM)

#Connect with the server
clien_sock.connect((host,port))
ser_response=clien_sock.recv(1024).decode("utf-8")
print(ser_response)
while  True:
    command=input("Enter the command for Day -> day |Date -> date |Time -> time and Exit -> quit or exit: ")
    clien_sock.sendall(command.encode("utf-8"))
    response=clien_sock.recv(1024).decode("utf-8")
    print(response)
    if  command.lower() == "quit" or command.lower() == "exit":
        clien_sock.close()
        break
 ```
 * 
    *  Import the socket module for socket programming. Define the server's host and port, and create a socket object (clien_sock) for the client. Connect to the server and receive and print the server's welcome message upon successful connection.
    ```{python} 
    import socket
    host = "localhost"
    port = 9990
    clien_sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    # Connect with the server
    clien_sock.connect((host, port))
    ser_response = clien_sock.recv(1024).decode("utf-8")
    print(ser_response)

* 
    * Enter a loop to continuously take input from the user. Send the command to the server and receive and print the response. If the user enters "quit" or "exit", close the client socket and break out of the loop.
    ```{python} 
    while True:
         command = input("Enter the command for Day -> day | Date -> date | Time -> time and Exit -> quit or exit: ")
         clien_sock.sendall(command.encode("utf-8"))
         response = clien_sock.recv(1024).decode("utf-8")
         print(response)
         if command.lower() == "quit" or command.lower() == "exit":
             clien_sock.close()
             break
# **Function Descriptions:**
  * ## Server-side:
    * **bind_ser:**
      *  Binds the server socket to the specified address and port, handling errors gracefully.
    * **con_accept:**
      *  Continuously listens for new connections, accepts them, adds them to the client list, and creates threads for message handling.
    * **send_response:** 
      * Welcomes new clients, receives and processes their commands, sends back the requested date or time information, and handles invalid commands and disconnections.
  * ## Client-side:
     * **Main program loop:**
       * Continuously prompts the user for commands, sends them to the server, displays received responses, and terminates the connection upon receiving "quit" or "exit" from the server.
        
# RESULT _ OUTPUT : 
 ![RESULT](https://github.com/ALFAJ01/dept.CST_CN_Pract/blob/master/7.Multi_Client_Through_Threading/Screenshot_20240122_102935.png)
# **ASSIGNMENT 8:** 
### Demostrate the simple Server - Client Program For handaling the multiple client through fork() method.
# **__Program Objectivity :__**
 * ####      Create a server-client application for handle multiple client by providing the simple server - client interface like day, date and time information upon user request through fork() function.
 * ### The server listens for client connections on a specific port and forks child processes to manage communication with each client.
 * #### The server listens for client connections and responds to commands to obtain the current day, date, or time.
 * #### The client allows users to input specific commands to retrieve the desired information and displays the received responses.
 # Abstract Approach:
 * #### The server uses sockets to listen for incoming client connections on a specific port.
 * #### Incoming connections trigger the server to fork a new child process to handle the client communication.
 * #### Each child process manages its assigned client independently, receiving commands, processing them, and sending responses.
 * #### This multiprocessing approach allows the server to serve multiple clients simultaneously, efficiently utilizing system resources. 
 * #### Commands like "quit" or "exit" terminate the connection.
# Algorithm For this Program :
*   ## Server :
     * #### Bind the server socket to the address and port.
     * #### Enter a loop:
         * Accept a new client connection.
         * Fork a child process to handle the client.
         * In the child process:
             * Send a welcome message to the client.
             * Continuously receive commands from the client.
                * Process the command:
                     * If "day", format and send the current day of the week.
                     * If "date", format and send the current date.
                     * If "time", format and send the current time.
                     * If "quit" or "exit", close the connection and remove the client.
                     * For invalid commands, send an error message.
             * Send the response to the client.
         * In the parent process:
             * Close the client socket to avoid resource leaks.
*   ## Client:
     * #### Create a socket and connect to the server's address and port.
     * #### Receive and print the welcome message sent by the server.
     * #### Enter a loop:
         * Prompt the user for a command (day, date, time, or quit/exit).
         * Send the command to the server.
         * Receive and display the server's response.
         * Check if the command was "quit" or "exit".
     * #### If user wants to exit, close the client socket and terminate the program.

# **Required Modules and Libraries:**
* ## socket:
     * Provides functionalities for socket communication.
* ## os:
   * Enables process management (fork, exit).
* ## datetime:
   * Offers tools for working with dates and times.
# CODE EXPAIN :
* **SERVER SIDE CODE :**
 ```{python} 
import socket
import os
from datetime import datetime

def send_response(client_socket, client_address):
    print(f"Accepted connection from {client_address[0]}:{client_address[1]}")
    print(f"<.......................PID: {os.getpid()} ...............>")

    wcmsg = "Welcome to the server"
    client_socket.sendall(wcmsg.encode("utf-8"))

    while True:
        try:
            command = client_socket.recv(1024).decode("utf-8")

            if command.lower() == "day":
                response = datetime.now().strftime("%A")
            elif command.lower() == "date":
                response = datetime.now().strftime("%y-%m-%d")
            elif command.lower() == "time":
                response = datetime.now().strftime("%H:%M:%S")
            elif command.lower() == "quit" or command.lower() == "exit":
                client_socket.close()
                break
            else:
                response = "You entered an invalid command"

            client_socket.sendall(response.encode("utf-8"))

        except Exception as e:
            print(f"Error handling client: {str(e)}")
            break

def handle_clients_in_process(server_socket):
    while True:  # Continuously accept clients
        client_socket, client_address = server_socket.accept()
        try:
            # Fork a child process to handle the client
            pid = os.fork()
            if pid == 0:  # Child process
                send_response(client_socket, client_address)
                os._exit(0)  # Terminate after handling the client
            else:  # Parent process
                client_socket.close()  # Close the socket in the parent
        except Exception as e:
            print(f"Error handling client: {str(e)}")

def bind_ser():
    host = "localhost"
    port = 9900

    server_sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    try:
        server_sock.bind((host, port))
        server_sock.listen(100)
        print(f"Server is listening on IP: {host} and Port: {port}")
        return server_sock  # Return the server socket
    except socket.error as msg:
        print("Server socket binding threw an error" + str(msg) + "\n" + "Retrying ....")
        return bind_ser()

def main():
    server_sock = bind_ser()

    while True:
        try:
            handle_clients_in_process(server_sock)
        except Exception as e:
            print(f"Error in main loop: {str(e)}")

if __name__ == "__main__":
    main()

 ```
 * 
    *  Import necessary modules: socket for socket programming, os for operating system related functions and for fork() , and datetime for getting current date and time.
    ```{python} 
    import socket
    import os
    from datetime import datetime
* 
    * Define a function send_response() to handle client requests. It prints the client's address and the process ID (PID) of the server.
    ```{python} 
    def send_response(client_socket, client_address):
    print(f"Accepted connection from {client_address[0]}:{client_address[1]}")
    print(f"<.......................PID: {os.getpid()} ...............>")

* 
    *    Send a welcome message to the client upon connection. Enter a loop to continuously receive commands from the client.
     ```{python}
    wcmsg = "Welcome to the server"
    client_socket.sendall(wcmsg.encode("utf-8"))

    while True:
        try:
            command = client_socket.recv(1024).decode("utf-8")

* 
     * Based on the command received from the client, prepare a response. If the command is "day", "date", or "time", send the current day, date, or time respectively. If the command is "quit" or "exit", close the client socket and break out of the loop. Otherwise, send a message indicating an invalid command.
     ```{python}
            if command.lower() == "day":
                response = datetime.now().strftime("%A")
            elif command.lower() == "date":
                response = datetime.now().strftime("%y-%m-%d")
            elif command.lower() == "time":
                response = datetime.now().strftime("%H:%M:%S")
            elif command.lower() == "quit" or command.lower() == "exit":
                client_socket.close()
                break
            else:
                response = "You entered an invalid command"

* 
    * Send the response to the client. Handle any exceptions that may occur during communication with the client.
    ```{python}
        client_socket.sendall(response.encode("utf-8"))

        except Exception as e:
            print(f"Error handling client: {str(e)}")
            break


* 
     *  Define a function handle_clients_in_process() to handle clients in a separate process. Continuously accept clients, fork a child process to handle each client, and close the socket in the parent process.
    ```{python}
    def handle_clients_in_process(server_socket):
         while True:  # Continuously accept clients
             client_socket, client_address = server_socket.accept()
             try:
                 # Fork a child process to handle the client
                 pid = os.fork()
                 if pid == 0:  # Child process
                     send_response(client_socket, client_address)
                     os._exit(0)  # Terminate after handling the client
                 else:  # Parent process
                     client_socket.close()  # Close the socket in the parent
             except Exception as e:
                 print(f"Error handling client: {str(e)}")

* 
     *  Define a function bind_ser() to bind the server socket to the host and port, and start listening for incoming connections. Retry if there's an error during binding.
    ```{python}
    def bind_ser():
        host = "localhost"
        port = 9900

        server_sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
         try:
             server_sock.bind((host, port))
             server_sock.listen(100)
             print(f"Server is listening on IP: {host} and Port: {port}")
             return server_sock  # Return the server socket
         except socket.error as msg:
             print("Server socket binding threw an error" + str(msg) + "\n" + "Retrying ....")
             return bind_ser()

* 
     *  The main function binds the server socket and enters a loop to handle clients in a separate process.
    ```{python}
    def main():
        server_sock = bind_ser()
    
        while True:
            try:
                handle_clients_in_process(server_sock)
            except Exception as e:
                print(f"Error in main loop: {str(e)}")

    if __name__ == "__main__":
        main()

* ## CLIENT SIDE CODE :
 ```{python} 
import socket
host="localhost"
port=9990
clien_sock=socket.socket(socket.AF_INET,socket.SOCK_STREAM)

#Connect with the server
clien_sock.connect((host,port))
ser_response=clien_sock.recv(1024).decode("utf-8")
print(ser_response)
while  True:
    command=input("Enter the command for Day -> day |Date -> date |Time -> time and Exit -> quit or exit: ")
    clien_sock.sendall(command.encode("utf-8"))
    response=clien_sock.recv(1024).decode("utf-8")
    print(response)
    if  command.lower() == "quit" or command.lower() == "exit":
        clien_sock.close()
        break
 ```
 * 
    *  Import the socket module for socket programming. Define the server's host and port, and create a socket object (clien_sock) for the client. Connect to the server and receive and print the server's welcome message upon successful connection.
    ```{python} 
    import socket
    host = "localhost"
    port = 9990
    clien_sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    # Connect with the server
    clien_sock.connect((host, port))
    ser_response = clien_sock.recv(1024).decode("utf-8")
    print(ser_response)

* 
    * Enter a loop to continuously take input from the user. Send the command to the server and receive and print the response. If the user enters "quit" or "exit", close the client socket and break out of the loop.
    ```{python} 
    while True:
         command = input("Enter the command for Day -> day | Date -> date | Time -> time and Exit -> quit or exit: ")
         clien_sock.sendall(command.encode("utf-8"))
         response = clien_sock.recv(1024).decode("utf-8")
         print(response)
         if command.lower() == "quit" or command.lower() == "exit":
             clien_sock.close()
             break
# **Function Descriptions:**
  * ## Server-side:
     * **send_response:**
        * Handles communication with a single client, welcoming them, receiving and processing commands, sending responses, and handling errors.
     * **handle_clients_in_process:** 
         * Continuously accepts new client connections, forks child processes to handle them, and closes the sockets in the parent process to avoid resource leaks.
     * **bind_ser:**
         * Binds the server socket to the specified address and port, handling errors gracefully.
     * **main:**
         * Establishes the server socket, enters a loop to continuously handle clients using handle_clients_in_process, and gracefully handles exceptions.
  * ## Client-side:
     * **Main program loop:**
       * Continuously prompts the user for commands, sends them to the server, displays received responses, and terminates the connection upon receiving "quit" or "exit" from the server.
        
# RESULT _ OUTPUT : 
 ![RESULT](https://github.com/ALFAJ01/dept.CST_CN_Pract/blob/master/8.MultipcocesThroughForkFunction/Screenshot_20240122_102642.png)
# ASSIGNMENT 9:
   * Write the Server - Client  Program for determine the byte order.
# Program Objective:
* The objective of this Python program is to establish a server-client interaction where the server provides information about its byte order to the client. The server sends whether it is in little-endian or big-endian order, and the client displays this information. The program also allows the client to exit the connection gracefully.

# Abstract Approach:
* To achieve the objective, the following approach is taken:
     * Socket Module:
         * The socket module is used for network communication between the server and client.
     * Byte Order:
         * The sys module is used to determine the byte order of the server.
     * Server:
        *  The server has two main functions: get_byte_order and start_server.
        *  get_byte_order(): Determines the byte order of the server using the sys module.
        *  start_server(): Creates a server socket, binds it to a specified host and port, and listens for incoming connections. It then sends the byte order information to the connected client.
     * Client:
        *  The client has one function: start_client.
        *  start_client(): Creates a client socket, connects to the server, receives the byte order information, and displays it. The client also has the option to exit the connection.

# Required Modules and Function Details:
*  Server Side (server.py):
    *  Imports:
        *  socket: For network communication.
        *  sys: For determining byte order.
    *  Functions:
        *  get_byte_order(): Determines the byte order of the server using the sys module.
        *  start_server(): Creates a server socket, binds it to a specified host and port, and listens for incoming connections. It sends the byte order information to the connected client.

*  Client Side (client.py):
    *  Imports:
        *  socket: For network communication.
    *  Functions:
        *  start_client(): Creates a client socket, connects to the server, receives the byte order information, and displays it. The client also has the option to exit the connection.

#  Usage of Modules and Functions:
*  Socket Module (socket):
    *  Used for creating server and client socket objects.
    *  Enables communication between the server and clients.
*  sys Module:
    *  Used to determine the byte order of the server.
*  Functions:
    *  get_byte_order(): Determines the byte order of the server.
    *  start_server(): Creates a server socket, binds it to a specified host and port, and sends the byte order information to the connected client.
    *  start_client(): Creates a client socket, connects to the server, receives the byte order information, and displays it. The client also has the option to exit the connection.
# CODE EXPAIN :
* **SERVER SIDE CODE :**
```{python}
import socket
import sys

def get_byte_order():
    if sys.byteorder == 'little':
        return 'Little-endian'
    else:
        return 'Big-endian'

def start_server():
    server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    server.bind(('localhost', 9990))
    server.listen(1)
    print("Server listening on port 9990")

    while True:
        client_socket, client_addr = server.accept()
        print(f"Accepted connection from {client_addr}")

        # Get byte order of the server
        byte_order = get_byte_order()

        # Send byte order information to the client
        client_socket.send(byte_order.encode('utf-8'))
        msg=client_socket.recv(1024)
        if msg.decode("utf-8").lower()== "quit" or "exit":
            client_socket.close()
            print("Connection closed")

if __name__ == "__main__":
    start_server()
```
*   
    *  Imports:
        *  import socket: Imports the socket module for network communication.
        *  import sys: Imports the sys module for system-related information.
    * Function get_byte_order():
        *  Defines a function get_byte_order() that determines the byte order of the system.
        *  Checks if the byte order is 'little' (little-endian) and returns 'Little-endian'.
        *  Otherwise, it returns 'Big-endian'.
    ```{python}
     def get_byte_order():
         if sys.byteorder == 'little':
             return 'Little-endian'
         else:
             return 'Big-endian'
*   
    *  Function start_server():
        *  Defines a function start_server() responsible for setting up the server.
        *  Creates a socket (socket.AF_INET for IPv4, socket.SOCK_STREAM for TCP).
        *  Binds the server to the host ('localhost') and port 9990.
        *  Listens for incoming connections with a backlog of 1.
        *  Prints a message indicating that the server is listening on port 9990.
    *  Server Loop:
        *  Uses a while True loop to continuously accept incoming connections.
        *  When a client connects, it prints a message indicating the acceptance and the client's address.
    *  Byte Order Retrieval and Sending:
        *  Calls the get_byte_order() function to determine the byte order of the server.
        *  Sends the byte order information to the connected client using client_socket.send().
    *  Client Communication:
        *  Receives a message (msg) from the client with a maximum length of 1024 bytes.
        *  Checks if the received message, converted to lowercase, is either "quit" or "exit."
        *  If the condition is met, it closes the client connection and prints a message indicating the closure.
    *  Main Block:
        *  In the main block (if __name__ == "__main__":), it calls the start_server() function to initiate the server.
    ```{python}
     def start_server():
         server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
         server.bind(('localhost', 9990))
         server.listen(1)
         print("Server listening on port 9990")

         while True:
             client_socket, client_addr = server.accept()
             print(f"Accepted connection from {client_addr}")
     
        # Get byte order of the server
             byte_order = get_byte_order()
     
             # Send byte order information to the client
             client_socket.send(byte_order.encode('utf-8'))
             msg=client_socket.recv(1024)
             if msg.decode("utf-8").lower()== "quit" or "exit":
                 client_socket.close()
                 print("Connection closed")
     
     if __name__ == "__main__":
         start_server()
# CODE EXPAIN :
* **CLIENT SIDE CODE :**
```{python} 
import socket

def start_client():
    client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    client.connect(('localhost', 9990))

    # Receive byte order information from the server
    byte_order = client.recv(1024).decode('utf-8')

    # Display the byte order information
    print(f"The byte order of the server is: {byte_order}")
    command=input("For Exit Write quit /Exit :")
    client.sendall(command.encode("utf-8"))
    if command == "quit":
        client.close()
        exit()

if __name__ == "__main__":
    start_client()
```

*   
    *   Imports:
        * import socket: Imports the socket module for network communication.
    ```{python}
     import socket'
*   
    *  Function start_client():
        * Defines a function start_client() responsible for setting up the client.
        * Creates a client socket (socket.AF_INET for IPv4, socket.SOCK_STREAM for TCP).
        * Connects the client socket to the server at 'localhost' and port 9990.
    ```{python}
     def start_client():
         client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
         client.connect(('localhost', 9990))
*   
    *   Byte Order Reception:
         *  Receives a message (byte_order) from the server with a maximum length of 1024 bytes.
         * Decodes the received bytes into a UTF-8 formatted string.
    ```{python}
      byte_order = client.recv(1024).decode('utf-8') 
    
*   
    *   Display Information and User Input:
        *  Prints a message displaying the byte order information received from the server.
        *  Prompts the user to input a command for exiting.
    ```{python}
     # Display the byte order information
     print(f"The byte order of the server is: {byte_order}")
     command = input("For Exit Write quit /Exit :")
*   
    *    Command Sending:
        *  Encodes the user input command into bytes using UTF-8 and sends it to the server using client.sendall().
    ```{python}
    client.sendall(command.encode("utf-8")) 
    
*   
    *  Client Exit Handling:
        *  Checks if the user input command is "quit."
        *  If true, it closes the client connection gracefully using client.close() and exits the program using exit().
    ```{python}
    if command == "quit":
        client.close()
        exit()
*   
    *    Main Block:
        *  In the main block (if __name__ == "__main__":), it calls the start_client() function to initiate the client.
    ```{python}
    if __name__ == "__main__":
        start_client()
     ```
  # RESULT OUTPUT :
  ![RESULT](https://github.com/ALFAJ01/dept.CST_CN_Pract/blob/master/9.ByteOrder/Screenshot_20240122_104353.png)
# ASSIGNMENT 10:
  * Write a server - client program for ping a host and recived and acknowledgement text whether the host is rechable or not 
# CODE :
  * ## SERVER SIDE CODE :
    ```{python} 
     import socket

     def server():
         host = 'localhost'
         port = 12345
     
         server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
         server_socket.bind((host, port))
         server_socket.listen(1)
     
         print(f"Server listening on {host}:{port}")
     
         client_socket, addr = server_socket.accept()
         print(f"Connection from {addr}")
     
         while True:
             data = client_socket.recv(1024).decode()
             if not data:
                 break
     
             print(f"Received: {data}")
     
             # Send acknowledgment back to the client
             client_socket.send("Ping Acknowledged".encode())

         client_socket.close()
         server_socket.close()

     if __name__ == "__main__":
         server()
    ```
    * ## CLIENT SIDE CODE :
      ```{python} 
      import socket

      def client():
            host = 'localhost'
            port = 12345

            client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
           client_socket.connect((host, port))

         while True:
                message = input("Enter message to ping the server (type 'exit' to quit): ")
                if message.lower() == 'exit':
                    break

        client_socket.send(message.encode())
             response = client_socket.recv(1024).decode()
      
                print(f"Server response: {response}")
      
           client_socket.close()

      if __name__ == "__main__":
           client()

      ```
# RESULT _ OUTPUT : 
![RESULT](https://github.com/ALFAJ01/dept.CST_CN_Pract/blob/master/10.ServerPingWithoutICMPPackage/Screenshot_20240122_104744.png)
