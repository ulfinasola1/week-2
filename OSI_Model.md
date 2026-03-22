# OSI Model – Layer by Layer (Physical → Application)

The **OSI Model (Open Systems Interconnection)** standardizes network communication into **7 layers**, each with specific responsibilities, protocols, and functions.  

---

## 1️⃣ Physical Layer
**Function:** Transmits raw bits over physical media.  
**Protocols/Standards:** Ethernet cables (Cat5/Cat6), Fiber optics, Wi-Fi, Bluetooth, 4G/5G.  
**Responsibilities:**  
- Defines electrical, optical, or radio signals  
- Specifies media types, connectors, voltages, and transmission methods  
- Handles the physical transmission of bits across the network  

---

## 2️⃣ Data Link Layer
**Function:** Provides reliable local delivery of frames between devices on the same network.  
**Protocols/Standards:** Ethernet (IEEE 802.3), Wi-Fi (IEEE 802.11), ARP.  
**Responsibilities:**  
- Encapsulates bits into frames  
- Adds MAC addresses for hardware identification  
- Detects and corrects errors at the local network  
- Manages flow control for local delivery  

---

## 3️⃣ Network Layer
**Function:** Handles logical addressing and routing of data across networks.  
**Protocols/Standards:** IPv4, IPv6, ICMP, OSPF, BGP.  
**Responsibilities:**  
- Assigns IP addresses to devices  
- Determines optimal routing paths  
- Handles fragmentation of large packets  
- Provides error reporting and diagnostics  

---

## 4️⃣ Transport Layer
**Function:** Provides end-to-end data delivery and manages data flow.  
**Protocols/Standards:** TCP (Transmission Control Protocol), UDP (User Datagram Protocol), SCTP.  
**Responsibilities:**  
- Segmentation and reassembly of data  
- Ensures reliable delivery (TCP) or fast delivery (UDP)  
- Performs error detection, correction, and flow control  
- Uses port numbers to identify applications  

---

## 5️⃣ Session Layer
**Function:** Manages sessions and connections between devices.  
**Protocols/Standards:** NetBIOS, RPC, API session tokens.  
**Responsibilities:**  
- Establishes, maintains, and terminates sessions  
- Controls dialog between devices  
- Supports checkpointing and recovery of interrupted sessions  

---

## 6️⃣ Presentation Layer
**Function:** Translates, formats, encrypts, and compresses data.  
**Protocols/Standards:** SSL/TLS, ASCII, EBCDIC, JPEG, MPEG, data serialization formats.  
**Responsibilities:**  
- Converts data into standard formats  
- Encrypts and decrypts data for security  
- Compresses or decompresses data for efficient transmission  

---

## 7️⃣ Application Layer
**Function:** Provides network services to end-user applications.  
**Protocols/Standards:** HTTP, HTTPS, FTP, SFTP, SMTP, IMAP, POP3, SIP.  
**Responsibilities:**  
- Interface for user applications to access the network  
- Handles data generation, message formatting, and user requests  

---

## 🔄 Data Flow Summary
1. **Physical:** Transmit raw bits.  
2. **Data Link:** Frame delivery on local network.  
3. **Network:** Routing and logical addressing.  
4. **Transport:** End-to-end delivery and segmentation.  
5. **Session:** Maintain and manage sessions.  
6. **Presentation:** Format, encrypt, and compress data.  
7. **Application:** Interface with user applications and provide network services.  


