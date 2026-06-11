# Multithreaded-File-Server-with-Access-Control

## Project Report

### Introduction

The Multithreaded File Server with Access Control is a C-based client-server application designed to allow multiple users to access files from a central server. The project demonstrates important operating system concepts such as multithreading, socket programming, synchronization, file handling, user authentication, and role-based access control.

The server accepts multiple client connections over TCP and creates a separate thread for each connected client. This allows several users to perform file operations at the same time while maintaining safe access to shared server files. The project is especially useful for understanding how concurrent systems must coordinate shared resources so that performance and correctness are both maintained.

In a normal file server, multiple clients may try to download, upload, or modify files at the same time. Without proper synchronization, this can lead to corrupted files, inconsistent reads, or overwritten data. This project addresses that problem by combining a multithreaded server design with a reader-writer style file locking mechanism and role-based permission checks.

### Objectives

- Build a TCP-based file server and client in C.
- Support concurrent client connections using POSIX threads.
- Provide secure user authentication using salted SHA-256 password hashing.
- Enforce role-based access control for file operations.
- Prevent file corruption by synchronizing concurrent read, write, download, upload, and modify operations.
- Maintain server activity logs for monitoring and debugging.
- Organize the implementation into separate modules for networking, authentication, file access, user management, and logging.

### System Overview

The project is divided into two main components: the server and the client.

The server listens for incoming client connections on a configured port. After a client connects, the server authenticates the user and then processes commands such as upload, download, modify, and list. Each client is handled in a separate detached thread, which allows the server to remain responsive to other clients.

The client provides a command-line interface where users can log in and request file operations. It communicates with the server using sockets and sends commands based on user input.

The server stores shared files inside the server file directory. Client requests are converted into file operations only after authentication and permission validation are complete. This separation ensures that an unauthenticated or unauthorized client cannot directly access server-side files.

### Architecture

The architecture follows a simple client-server model:

1. The server starts and initializes the logger, user database, and file handling system.
2. The server creates a TCP socket, binds it to a port, and waits for incoming clients.
3. When a client connects, the server accepts the connection and creates a new thread.
4. The client thread receives login credentials and authenticates the user.
5. After successful login, the thread enters a command loop and processes user commands.
6. File commands are checked against the user's role before execution.
7. File access is synchronized using mutexes and semaphores to avoid race conditions.
8. When the client exits or disconnects, the socket is closed and the thread ends.

This architecture keeps the main server thread focused on accepting new clients while worker threads handle individual client sessions.

### Main Modules

- `server.c`: Starts the server, initializes logging, loads users, initializes file handling, listens for clients, and creates client handler threads.
- `client_handler.c`: Handles authentication and processes client commands after login.
- `file_handler.c`: Manages synchronized file access using mutexes and semaphores.
- `user_auth.c`: Implements user loading, password hashing, salt generation, authentication, and user database operations.
- `user_manager.c`: Provides command-line options to add, list, and delete users.
- `logger.c`: Records server events such as startup, authentication, commands, file transfers, and disconnects.
- `client.c`: Provides the interactive client interface for upload, download, modify, list, help, and exit commands.

The modular structure makes the project easier to understand and maintain. Authentication logic is separated from file access logic, and networking code is separated from user management operations.

### Access Control

The system uses role-based access control. User records are stored in a `users` file with the format:

```text
username:password_hash:salt:role
```

The supported roles are:

- `read`: Can download and view available files.
- `write`: Can upload and download files.
- `modify`: Can upload, download, and modify existing files.

Passwords are not stored directly. During user creation, the system generates a random salt, combines it with the password, and stores the SHA-256 hash. During login, the entered password is hashed with the stored salt and compared with the saved hash.

Access control is enforced on the server side inside the client handler. This is important because client-side checks alone are not secure. Even if a client program were modified, the server would still reject operations that do not match the user's role.

### Authentication Process

The authentication process works as follows:

1. The client connects to the server.
2. The client sends the username and password.
3. The server loads user records from the users file.
4. The server finds the matching username.
5. The server hashes the entered password with the stored salt.
6. The computed hash is compared with the stored password hash.
7. If the hashes match, the server sends an authentication success response.
8. If authentication fails, the connection is closed.

Using salted hashes improves security because two users with the same password will still have different stored hash values. It also protects against simple precomputed hash attacks.

### Concurrency and Synchronization

The server uses POSIX threads to handle multiple clients at the same time. Since multiple clients may request the same file, synchronization is required to protect shared files from inconsistent access.

The file handler implements a reader-writer style locking mechanism:

- Multiple clients can read or download the same file at the same time.
- A write or modify operation gets exclusive access to the file.
- If a file is being modified, read and download requests must wait.
- If a file is being read or downloaded, modify requests must wait.
- Uploads use a directory-level mutex during file creation to prevent duplicate filename races.

This design improves performance by allowing safe parallel reads while still protecting files during write operations.

Each file has its own synchronization entry. This means activity on one file does not unnecessarily block activity on another file. For example, one client can download `sample.txt` while another client modifies a different file, as long as both operations do not target the same file.

The implementation uses semaphores and mutexes together. Mutexes protect shared counters such as the active reader count, while semaphores control whether readers or writers may access a file. The first reader locks out writers, and the last reader releases the writer lock. A writer must wait until all current readers are finished before modifying the file.

### Supported Operations

The application supports the following commands after login:

- `upload <filename>`: Uploads a new file to the server. The filename must be unique.
- `download <filename>`: Downloads an existing file from the server.
- `modify <filename>`: Downloads a file for editing and uploads the modified version back to the server.
- `list`: Lists files available on the server.
- `help`: Displays client-side command help.
- `exit`: Closes the client session.

The permission model ensures that users can only execute the operations assigned to their role. For example, a user with only read permission cannot upload or modify files.

### Features

- Multi-client support through thread-based request handling.
- User login with salted SHA-256 password verification.
- Role-based permission checks before file operations.
- File upload with duplicate filename prevention.
- File download from the server file directory.
- File modification with exclusive locking.
- File listing command.
- Server logging for important events.
- CMake-based build configuration.

### Build and Execution

The project uses CMake for build configuration. The server and client can be built using the provided CMake files, and helper scripts are included for running the server and client.

Typical execution steps are:

1. Build the project using CMake.
2. Start the server.
3. Create or verify users using the user manager.
4. Start one or more clients.
5. Log in with valid credentials.
6. Perform file operations according to the assigned role.

The server displays the available IP addresses and port when it starts. The client connects to the configured server address and then enters an interactive command loop.

### Logging

The server includes logging support to record important runtime events. Logs help track server startup, user authentication attempts, client commands, file transfers, modification operations, and client disconnections.

Logging is useful for debugging because a multithreaded server can process many operations at the same time. Without logs, it becomes difficult to understand the order of events or identify which client caused a problem.

### Technologies Used

- C programming language
- POSIX sockets
- POSIX threads
- Mutexes and semaphores
- OpenSSL SHA-256 and random byte generation
- CMake build system

### Security Considerations

The project includes several basic security mechanisms. Passwords are stored as salted SHA-256 hashes instead of plaintext values. File operations are allowed only after successful login. Permission checks are performed on the server side. The upload operation also checks for duplicate filenames before creating a new file.

However, the current network communication is not encrypted. User credentials and file data are sent through the socket protocol without TLS. For a production system, encrypted transport would be necessary. The project is best understood as an educational implementation that focuses on operating system and networking concepts.

### Testing Approach

The project can be tested by running the server and starting multiple client instances. Useful test cases include:

- Logging in with valid and invalid credentials.
- Uploading a file with a unique name.
- Attempting to upload a duplicate filename.
- Downloading the same file from multiple clients at the same time.
- Attempting to modify a file while another client is downloading it.
- Checking whether users with insufficient roles are denied access.
- Listing files after uploads and modifications.

These tests verify authentication, access control, concurrent reads, exclusive writes, and general client-server communication.

### Limitations and Future Enhancements

The current implementation uses a simple custom TCP protocol and a local text-based user database. The server IP address is configured directly in the client code, which makes deployment less flexible. The protocol also uses simple messages and null-byte markers for transfer completion, which may need to be strengthened for very large or binary-heavy transfers.

Future improvements could include:

- Encrypted communication using TLS.
- Configurable server IP and port values.
- Stronger input validation for filenames and commands.
- Better handling of very large files.
- Improved client-side error recovery.
- A database-backed user store.
- More detailed audit logs.
- A cleaner protocol with explicit message headers and file sizes.
- Administrative commands for monitoring active clients.

### Conclusion

The project successfully implements a multithreaded file server with authentication and access control. It demonstrates how operating system concepts can be applied to a practical networking application. By combining threads, semaphores, mutexes, socket programming, and secure password hashing, the system supports concurrent file access while preserving data consistency and enforcing user permissions.

Overall, the project shows how a file server can handle multiple clients safely by using synchronization mechanisms and server-side authorization. It is a strong practical example of how concurrency, security, and networking concepts work together in system software.
