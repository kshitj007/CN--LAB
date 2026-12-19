# CN-LAB

Computer Networks lab programs written in Python.

## Programs

| Program | Files | Description |
|---|---|---|
| DNS resolution using TCP | `dns_client.py`, `dns_server.py` | The client sends a domain name to the server. The server resolves it and returns the IP addresses. |
| DNS resolution example | `first_program_client.py`, `first_program_server.py` | An additional client-server example for domain-name resolution. |
| UDP client-server messaging | `udp_client.py`, `udp_server.py` | Exchanges messages using UDP. Type `exit` to stop the client and server. |
| TCP file transfer | `tcpclient.py`, `tcpserver.py` | Transfers a file from the client to the server. The server saves received files in the `received_files` directory. |

## Requirements

- Python 3
- No third-party Python packages are required. The programs use Python's standard library.

## How to run

Open two terminals in the project folder for each client-server program. Start the server in one terminal, then run the matching client in the other.

### 1. DNS resolution using TCP

Terminal 1:

```bash
python dns_server.py
```

Terminal 2:

```bash
python dns_client.py
```

Enter a domain name, such as `google.com`, when prompted.

### 2. DNS resolution example

Terminal 1:

```bash
python first_program_server.py
```

Terminal 2:

```bash
python first_program_client.py
```

Enter a domain name when prompted.

### 3. UDP client-server messaging

Terminal 1:

```bash
python udp_server.py
```

Terminal 2:

```bash
python udp_client.py
```

Enter messages in the client. Type `exit` to stop the client and server.

### 4. TCP file transfer

Terminal 1:

```bash
python tcpserver.py
```

Terminal 2:

```bash
python tcpclient.py
```

When prompted, enter the full path of the file you want to send. The server creates the `received_files` directory automatically and saves the received file there.

The TCP file-transfer program uses port `5001`. The UDP example also uses port `5001`, but UDP and TCP are separate transport protocols, so they can use the same port number.

## Additional Lab Execution

The following table displays lab execution screenshots in three columns.

<table>
  <tr>
    <th>Screenshot 1</th>
    <th>Screenshot 2</th>
    <th>Screenshot 3</th>
  </tr>
  <tr>
    <td><img src="screenshots/screenshot1.png" alt="Lab execution screenshot 1" width="320"></td>
    <td><img src="screenshots/screenshot2.png" alt="Lab execution screenshot 2" width="320"></td>
    <td><img src="screenshots/screenshot3.png" alt="Lab execution screenshot 3" width="320"></td>
  </tr>
</table>

Add the three original screenshot files to the `screenshots/` directory using these exact names:
`screenshot1.png`, `screenshot2.png`, and `screenshot3.png`.

## Notes

- The examples use localhost addresses and are configured for testing on the same computer.
- For communication between different computers, change the client's host setting to the server computer's reachable IPv4 address.
- Allow the required port through the server computer's firewall when testing across a network.
- Run the matching server before starting its client.
