# Computer Networks Practical – Walkthrough

This guide is based on the Java source files and Packet Tracer files in `CN Exam.zip`. It covers how to compile and run each program, where two terminals are needed, and example inputs. Some programs contain fixed sample data in the source code, so they do not ask for input.

> **Important:** Run the commands from the folder indicated. All files in `SlidingWindow/` declare `package SlidingWindow;`, so compile and run those classes from the **parent `CN Exam` folder**. The Java files in `DNS`, `Error Detection`, `Line Encoding`, `Packet Analyzer`, `TCP`, and `UDP` do not declare packages and should be run from their own folders.

---

## 1. Initial setup

### Extract and open the folder

1. Extract `CN Exam.zip`.
2. Open the extracted `CN Exam` folder in VS Code, or open a terminal in that folder.
3. Check that Java is installed:

```bash
java -version
javac -version
```

### Basic Java commands

For a Java file without a package declaration, run these commands from the directory containing the file:

```bash
javac FileName.java
java FileName
```

For files in the `SlidingWindow` package, run from the parent `CN Exam` directory:

```bash
javac SlidingWindow/FileName.java
java SlidingWindow.ClassName
```

Use the exact capitalization shown. Java class names are case-sensitive. For client/server programs, open two terminal windows and start the receiver/server first.

---

## 2. DNS lookup

**File:** `DNS/DNSLookup.java`  
**Terminals:** 1

```bash
cd DNS
javac DNSLookup.java
java DNSLookup
```

The program displays a menu:

- `1` – Domain name to IP address
- `2` – IP address to hostname

### Example: domain to IP

```text
Enter your choice: 1
Enter domain name (e.g., google.com): google.com
```

The program displays the IP address(es) returned by DNS. Results can vary depending on DNS and network conditions.

### Example: IP to hostname

```text
Enter your choice: 2
Enter IP address: 8.8.8.8
```

The program attempts a reverse hostname lookup. A hostname may not be available for every IP address.

---

## 3. Error detection

### 3.1 CRC – Cyclic Redundancy Check

**File:** `Error Detection/CRC.java`  
**Terminals:** 1

```bash
cd "Error Detection"
javac CRC.java
java CRC
```

Menu options:

- `1` – CRC sender: generate a transmitted frame
- `2` – CRC receiver: verify a received frame
- `3` – Exit

### Generate a frame

```text
Enter choice: 1
Enter message bits: 1101011011
Enter generator polynomial (e.g. x^3 + x + 1): x^3 + x + 1
```

The program prints the binary generator, padded message, CRC remainder, and transmitted frame. For `x^3 + x + 1`, the binary generator is `1011`.

### Verify a frame

Copy the **Transmitted frame** printed by the sender:

```text
Enter choice: 2
Enter received frame: <paste the transmitted frame>
Enter generator polynomial: x^3 + x + 1
```

A zero remainder is reported as “No error detected by CRC.” To demonstrate detection, change one bit in the copied frame and run the receiver option again. The result depends on the changed bit pattern and generator.

### 3.2 Hamming code

**File:** `Error Detection/HammingCode.java`  
**Terminals:** 1

```bash
javac HammingCode.java
java HammingCode
```

Menu options:

- `1` – Generate Hamming code
- `2` – Detect and correct an error
- `3` – Exit

The program asks for parity type:

- `1` – Even parity
- `2` – Odd parity

### Generate

```text
Enter your choice: 1
Parity type (1 = Even, 2 = Odd): 1
Enter data bits: 1011
```

Copy the generated Hamming code from the output.

### Detect and correct

```text
Enter your choice: 2
Parity type (1 = Even, 2 = Odd): 1
Enter received Hamming code: <paste the generated code>
```

To test correction, change exactly one bit in the generated code before entering it. The program reports the error position (counted from the right) and the corrected code when it can correct the syndrome.

---

## 4. Line encoding

**File:** `Line Encoding/LineEncoding.java`  
**Terminals:** 1

```bash
cd "Line Encoding"
javac LineEncoding.java
java LineEncoding
```

Menu:

1. Unipolar NRZ
2. Polar NRZ-L
3. Polar NRZ-I
4. Polar RZ
5. Bipolar AMI
6. Manchester encoding
7. Differential Manchester encoding
8. Display all waveforms
9. Exit

### Example: display all waveforms

```text
Enter your choice (1-9): 8
Enter Binary Data: 1011001
```

### Example: Manchester only

```text
Enter your choice (1-9): 6
Enter Binary Data: 1011001
```

Try short bit sequences such as `1010`, `1100`, and `1011001` to compare transitions and voltage levels. Enter only `0` and `1` characters.

---

## 5. Packet analyzer

**File:** `Packet Analyzer/PacketAnalyzer.java`  
**Terminals:** 1

```bash
cd "Packet Analyzer"
javac PacketAnalyzer.java
java PacketAnalyzer
```

The program asks:

```text
Enter full path of .pcap file:
```

Enter the full path to a **classic `.pcap` capture file**. The source explicitly rejects `.pcapng` files.

Examples:

macOS:

```text
/Users/yourname/Downloads/sample.pcap
```

Windows:

```text
C:\Users\YourName\Downloads\sample.pcap
```

### Create a capture with Wireshark

1. Open Wireshark and select the active network interface.
2. Start capturing packets.
3. Generate some traffic, for example by visiting a website.
4. Stop the capture.
5. Save/export it in classic `.pcap` format.
6. Enter its full path in the Java program.

The analyzer displays packet details including Ethernet addresses/type and, for supported IPv4 packets, IP header fields and TCP or UDP header information. A `.pkt` Cisco Packet Tracer file is **not** a `.pcap` capture and cannot be used as the input here.

---

## 6. Sliding Window and ARQ programs

All files in this section are in the `SlidingWindow` Java package. Run commands from the extracted `CN Exam` parent folder, not from inside `SlidingWindow`.

### 6.1 Stop-and-Wait ARQ – UDP client/server

Files:

- `SlidingWindow/StopnWait_Server.java`
- `SlidingWindow/StopnWait_Client.java`

**Terminals:** 2  
**UDP port:** 3333

Terminal 1 – server:

```bash
javac SlidingWindow/StopnWait_Server.java
java SlidingWindow.StopnWait_Server
```

Terminal 2 – client:

```bash
javac SlidingWindow/StopnWait_Client.java
java SlidingWindow.StopnWait_Client
```

The client has the message `1010` hard-coded in the source; it does not ask for message input. It sends one bit at a time, waits for the matching ACK, and toggles the sequence number between `0` and `1`. The client uses a five-second timeout and retransmits when an ACK is not received.

### 6.2 Go-Back-N ARQ – UDP client/server

Files:

- `SlidingWindow/GonBack_Server.java`
- `SlidingWindow/GonBack_Client.java`

**Terminals:** 2  
**UDP port:** 3333

Terminal 1 – server:

```bash
javac SlidingWindow/GonBack_Server.java
java SlidingWindow.GonBack_Server
```

Terminal 2 – client:

```bash
javac SlidingWindow/GonBack_Client.java
java SlidingWindow.GonBack_Client
```

The client uses values already defined in the source:

- Message: `101011001`
- Sequence number bits: `n = 3`
- Sequence numbers: `0` through `7`
- Window size: `4`
- Maximum permitted Go-Back-N window for three sequence bits: `2^3 - 1 = 7`

No message input is required. The receiver/server source controls its receive/ACK behaviour; follow the prompts printed by that program if it asks for a decision. Do not run this and the Stop-and-Wait UDP pair at the same time because both server programs bind UDP port `3333`.

### 6.3 1-Bit ARQ – TCP sender/receiver

Files:

- `SlidingWindow/Receiver_1bitARQ.java`
- `SlidingWindow/Sender_1bitARQ.java`

**Terminals:** 2  
**TCP port:** 6000

Terminal 1 – receiver:

```bash
javac SlidingWindow/Receiver_1bitARQ.java
java SlidingWindow.Receiver_1bitARQ
```

Start the receiver first; it listens on port `6000`.

Terminal 2 – sender:

```bash
javac SlidingWindow/Sender_1bitARQ.java
java SlidingWindow.Sender_1bitARQ
```

Example input:

```text
Enter data bits: 1010
Enter time bound (ms): 1000
```

For each frame, the sender asks which transmission case to simulate:

- `1` – Normal transmission
- `2` – ACK lost
- `3` – Frame lost

Choose `1` for a normal run. Choose `2` or `3` to demonstrate loss and retransmission. The timeout must be at least `100` milliseconds.

### 6.4 Go-Back-N ARQ – peer-to-peer UDP

**File:** `SlidingWindow/GoBackNPeer.java`  
**Terminals:** 2

Compile from the `CN Exam` parent directory:

```bash
javac SlidingWindow/GoBackNPeer.java
```

Terminal 1 – receiver:

```bash
java SlidingWindow.GoBackNPeer
```

Example receiver input:

```text
Enter choice: 2
Enter listening port: 5000
Enter sequence number bits (n, must match sender): 3
```

Terminal 2 – sender:

```bash
java SlidingWindow.GoBackNPeer
```

Example sender input:

```text
Enter choice: 1
Enter receiver IP address: 127.0.0.1
Enter receiver port: 5000
Enter sequence number bits (n, e.g. 3 for 0-7): 3
Enter the message to send: HELLO
```

The sender and receiver must use the same sequence-number bit count. The receiver interactively decides whether to accept or drop incoming frames; use the receiver's displayed options to demonstrate normal delivery or frame loss.

### 6.5 Stop-and-Wait – peer-to-peer UDP

**File:** `SlidingWindow/StopWaitPeer.java`  
**Terminals:** 2

Compile:

```bash
javac SlidingWindow/StopWaitPeer.java
```

Terminal 1 – receiver:

```bash
java SlidingWindow.StopWaitPeer
```

Example receiver input:

```text
Enter choice: 2
Enter listening port: 5001
```

Terminal 2 – sender:

```bash
java SlidingWindow.StopWaitPeer
```

Example sender input:

```text
Enter choice: 1
Enter receiver IP address: 127.0.0.1
Enter receiver port: 5001
Enter the message to send: HELLO WORLD
```

The program divides the message into frames of up to four characters. The receiver can choose to send an ACK or withhold the ACK to simulate loss. This version demonstrates basic stop-and-wait behaviour; unlike the bit-oriented ARQ program, it sends text chunks.

### 6.6 ARQPeer – peer-to-peer UDP

**File:** `SlidingWindow/ARQPeer.java`  
**Terminals:** 2

Compile:

```bash
javac SlidingWindow/ARQPeer.java
```

Run the class in both terminals:

```bash
java SlidingWindow.ARQPeer
```

Choose receiver mode (`2`) in one terminal and sender mode (`1`) in the other. The receiver asks for a listening port; the sender asks for the receiver IP and port. Use `127.0.0.1` when both terminals are on the same computer. The sender then asks for the number of information bits and each bit (`0` or `1`). The receiver's menu handles ACK decisions and associated ACK fields. Follow the exact prompts displayed by the program; this implementation includes parity/ACK handling, so its input sequence is longer than the simpler peer-to-peer examples above.

---

## 7. TCP programs

The TCP files do not use a Java package. Run commands from inside the `TCP` folder.

### 7.1 TCP calculator

Files:

- `TCP/CalculatorServer.java`
- `TCP/CalculatorClient.java`

**Terminals:** 2  
**TCP port:** 5001

Terminal 1 – server:

```bash
cd TCP
javac CalculatorServer.java
java CalculatorServer
```

Terminal 2 – client (open another terminal and enter the TCP folder):

```bash
cd TCP
javac CalculatorClient.java
java CalculatorClient
```

Example input:

```text
Enter server IP address (127.0.0.1 for local): 127.0.0.1
Enter your choice: 1
Enter operation: ADD
Enter first number: 20
Enter second number: 10
```

The server returns the result. The client menu also offers a trigonometry calculator; use operation names shown by its prompts (such as `SIN`, `COS`, or `TAN`) and enter the angle in degrees.

### 7.2 TCP multiclient chat

Files:

- `TCP/ChatServer.java`
- `TCP/ChatClient.java`

**Terminals:** 2 or more  
**TCP port:** 5003

Terminal 1 – server:

```bash
cd TCP
javac ChatServer.java
java ChatServer
```

Terminal 2 – client:

```bash
cd TCP
javac ChatClient.java
java ChatClient
```

Example client input:

```text
Enter server IP (127.0.0.1 for same computer): 127.0.0.1
Enter your username: Ishika
```

Run another client in a third terminal with a different username to test multiple clients. Enter `/exit` to leave the chat.

### 7.3 TCP file transfer

Files:

- `TCP/FileTransferServer.java`
- `TCP/FileTransferClient.java`

**Terminals:** 2  
**TCP port:** 5002

Terminal 1 – server:

```bash
cd TCP
javac FileTransferServer.java
java FileTransferServer
```

Terminal 2 – client:

```bash
cd TCP
javac FileTransferClient.java
java FileTransferClient
```

Example client input:

```text
Enter your choice: 1
Enter receiver IP address (127.0.0.1 for local): 127.0.0.1
Enter full path of the file: /Users/yourname/Downloads/song.mp3
```

The client menu offers audio and video transfer. Use a real file path and select the matching type. The server saves received files in its `received_files` directory (relative to the server's working directory, as implemented in the source).

### 7.4 TCP menu – chat or file transfer

**File:** `TCP/TCPMenu.java`  
**Terminals:** 2

```bash
cd TCP
javac TCPMenu.java
java TCPMenu
```

The menu offers:

- `1` – Say Hello to Each Other (chat)
- `2` – File Transfer
- `3` – Exit

For chat, select `1` on both computers/terminals. Choose role `1` (server/Peer A) in one terminal and role `2` (client/Peer B) in the other. The client enters `127.0.0.1` for a same-computer test. The chat uses TCP port `5008`.

For file transfer, select `2`. Choose `1` (Receive File) on the receiver and `2` (Send File) on the sender. The sender enters the receiver IP and the full path of the file. The file-transfer service uses TCP port `5001`.

### 7.5 Peer-to-peer TCP chat

**File:** `TCP/PeerToPeerChat.java`  
**Terminals:** 2  
**TCP port:** 5003

```bash
cd TCP
javac PeerToPeerChat.java
java PeerToPeerChat
```

Run the program in both terminals.

Terminal 1:

```text
Enter your role (1-Listen, 2-Connect): 1
```

Terminal 2:

```text
Enter your role (1-Listen, 2-Connect): 2
```

The connecting peer connects to `127.0.0.1` on port `5003`. Use this only when testing locally; for two different computers, use the listening computer's reachable IP address (the source's client connection address may need to be changed if it is hard-coded to localhost). Enter `/exit` to leave the chat.

---

## 8. UDP programs

Run these files from inside the `UDP` folder.

### 8.1 UDP multiclient chat

Files:

- `UDP/UDPChatServer.java`
- `UDP/UDPChatClient.java`

**Terminals:** 2 or more  
**UDP port:** 5004

Terminal 1 – server:

```bash
cd UDP
javac UDPChatServer.java
java UDPChatServer
```

Terminal 2 – client:

```bash
cd UDP
javac UDPChatClient.java
java UDPChatClient
```

Example input:

```text
Enter server IP (127.0.0.1 for same computer): 127.0.0.1
Enter your username: Ishika
```

Run additional clients in separate terminals with different usernames. Enter `/exit` to leave.

### 8.2 UDP file transfer

Files:

- `UDP/UDPReceiver.java`
- `UDP/UDPSender.java`

**Terminals:** 2  
**UDP port:** 9876 (default)

Terminal 1 – receiver:

```bash
cd UDP
javac UDPReceiver.java
java UDPReceiver
```

When asked for a destination folder, press Enter to use the current directory, or enter a folder path.

Terminal 2 – sender:

```bash
cd UDP
javac UDPSender.java
java UDPSender
```

Example input for a text file:

```text
Select file type: 2
Enter full path of the Text file to send: /Users/yourname/Desktop/test.txt
Enter receiver IP (blank = localhost):
Enter receiver port (blank = 9876):
```

Press Enter for the default localhost address and port when testing on one computer. The sender menu supports script, text, audio, and video files. The receiver reports the final saved path. The implementation includes packet sequencing and retry/acknowledgment behaviour; UDP itself does not guarantee delivery.

### 8.3 Peer-to-peer UDP chat

**File:** `UDP/PeerToPeerUDP.java`  
**Terminals:** 2

Run in both terminals:

```bash
cd UDP
javac PeerToPeerUDP.java
java PeerToPeerUDP
```

Terminal 1 example:

```text
Enter your username: Ishika
Enter your local port: 6000
Enter peer IP (127.0.0.1): 127.0.0.1
Enter peer port: 6001
```

Terminal 2 example:

```text
Enter your username: Student2
Enter your local port: 6001
Enter peer IP (127.0.0.1): 127.0.0.1
Enter peer port: 6000
```

The local port on one peer must match the peer port entered on the other. Enter `/exit` to leave.

---

## 9. Cisco Packet Tracer files

The archive contains these Packet Tracer project files:

- `Cisco/RIP.pkt`
- `Cisco/subnetting_1.pkt`
- `Cisco/Cisco Packet Tracer - OSPF.pkt`

These are Packet Tracer topologies, not Java programs.

### Open and inspect a topology

1. Open Cisco Packet Tracer.
2. Choose **File → Open** and select one of the `.pkt` files.
3. Wait for the topology to load.
4. Select a router and open its **CLI** tab.
5. Press Enter if prompted, then use the relevant commands.

Useful router commands:

```text
enable
show ip interface brief
show ip route
show running-config
```

For RIP:

```text
show ip protocols
```

For OSPF:

```text
show ip ospf neighbor
show ip route ospf
```

To test connectivity, open a PC's **Desktop → Command Prompt** and run `ping` with an IP address that exists in the topology, for example:

```text
ping 192.168.1.1
```

Use the actual addresses configured in the opened `.pkt` file; do not assume the example address belongs to your topology.

---

## 10. Common errors and fixes

### `Could not find or load main class`

- Check that compilation succeeded.
- Check the spelling and capitalization of the class name.
- For `SlidingWindow` classes, run from the `CN Exam` parent folder and include the package name when running, e.g. `java SlidingWindow.GoBackNPeer`.
- For the other folders, run from the folder containing the `.java` file and use `java ClassName`.

### `Address already in use` / bind error

Another program may already be using that port. Stop the earlier process with `Ctrl + C` before starting another server on the same port. In particular:

- `StopnWait_Server` and `GonBack_Server` both use UDP port `3333`.
- `ChatServer` and `PeerToPeerChat` use TCP port `5003`.

### Client cannot connect / no response

- Start the server or receiver first.
- Confirm both programs use the same port.
- For two terminals on the same computer, use `127.0.0.1` where the program asks for the server/receiver IP.
- Check that the server is still running and that the firewall is not blocking the connection.

### `File not found`

Enter the complete path to an existing file. Check spelling, spaces, and file extension. On Windows, use a path such as `C:\Users\YourName\Desktop\test.txt`.

### Packet analyzer rejects the capture

Use a classic `.pcap` file. The source does not accept `.pcapng` files or Cisco Packet Tracer `.pkt` files.

---

## 11. Quick practical reference

| Practical | Java file(s) | Terminals | Port / note |
|---|---|---:|---|
| DNS lookup | `DNSLookup.java` | 1 | Internet/DNS may be needed |
| CRC | `CRC.java` | 1 | Sender and receiver are menu options |
| Hamming code | `HammingCode.java` | 1 | Generate, then test a changed bit |
| Line encoding | `LineEncoding.java` | 1 | Enter binary data |
| Packet analyzer | `PacketAnalyzer.java` | 1 | Classic `.pcap` input |
| Stop-and-Wait UDP | `StopnWait_Server`, `StopnWait_Client` | 2 | UDP 3333; fixed message `1010` |
| Go-Back-N UDP | `GonBack_Server`, `GonBack_Client` | 2 | UDP 3333; fixed message `101011001` |
| 1-Bit ARQ TCP | `Receiver_1bitARQ`, `Sender_1bitARQ` | 2 | TCP 6000 |
| Go-Back-N peer UDP | `GoBackNPeer.java` | 2 | Choose sender/receiver roles |
| Stop-and-Wait peer UDP | `StopWaitPeer.java` | 2 | Choose sender/receiver roles |
| ARQ peer UDP | `ARQPeer.java` | 2 | Choose sender/receiver roles |
| TCP calculator | `CalculatorServer`, `CalculatorClient` | 2 | TCP 5001 |
| TCP chat | `ChatServer`, `ChatClient` | 2+ | TCP 5003 |
| TCP file transfer | `FileTransferServer`, `FileTransferClient` | 2 | TCP 5002 |
| TCP menu | `TCPMenu.java` | 2 | Chat 5008; file transfer 5001 |
| TCP peer chat | `PeerToPeerChat.java` | 2 | TCP 5003 |
| UDP chat | `UDPChatServer`, `UDPChatClient` | 2+ | UDP 5004 |
| UDP file transfer | `UDPReceiver`, `UDPSender` | 2 | UDP 9876 by default |
| UDP peer chat | `PeerToPeerUDP.java` | 2 | Enter matching peer/local ports |
| RIP topology | `RIP.pkt` | Packet Tracer | Cisco Packet Tracer |
| Subnetting topology | `subnetting_1.pkt` | Packet Tracer | Cisco Packet Tracer |
| OSPF topology | `Cisco Packet Tracer - OSPF.pkt` | Packet Tracer | Cisco Packet Tracer |

**Practical tip:** First run each program once with normal inputs. After it works, practise the error/loss cases (CRC bit change, Hamming single-bit error, ARQ frame/ACK loss) so you can explain the output during the viva.
