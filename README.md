# CN-LAB

Computer Networks lab programs written in Python.

## Programs

| Program | Files | Description |
|---|---|---|
| TCP DNS client-server | `dns_client.py`, `dns_server.py` | Client sends a domain name to the server. The server resolves it and returns IPv4 addresses. |
| TCP client-server | `first_program_client.py`, `first_program_server.py` | Basic TCP client and server communication. |
| UDP client-server | `udp_client.py`, `udp_server.py` | Sends messages between a UDP client and server. Type `exit` to stop the client. |

## Requirements

- Python 3
- No third-party Python packages are required.

## Run the programs

Open two terminals in the project folder.

### DNS client-server

1. Start the server: `python dns_server.py`
2. In the second terminal, run: `python dns_client.py`
3. Enter a domain name, such as `google.com`.

### TCP client-server

1. Start the server: `python first_program_server.py`
2. In the second terminal, run: `python first_program_client.py`

### UDP client-server

1. Start the server: `python udp_server.py`
2. In the second terminal, run: `python udp_client.py`
3. Enter messages. Type `exit` to stop the client.

## Screenshots

See the [screenshots](screenshots/) folder for program output and VS Code captures.

## Note

The examples use `127.0.0.1` and are intended to run on the same computer. For communication between different computers, change the host address to the server computer's reachable IP address and allow the selected port through the firewall.
