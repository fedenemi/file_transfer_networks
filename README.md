# File Transfer Protocol

A reliable file transfer application implementing client-server architecture with UDP-based transport and error recovery mechanisms.

## Overview

This project implements a reliable file transfer system using UDP as the transport protocol with custom RDT (Reliable Data Transfer) extensions. The system implements a client-server architecture with two error recovery protocols: Stop & Wait and Selective Repeat.

## Features

- **Upload**: Transfer files from client to server with custom naming
- **Download**: Transfer files from server to client with custom destination
- **Reliable Data Transfer**: Two protocol implementations:
  - **Stop & Wait (saw)**: Simple protocol alternating between sequence numbers 0 and 1
  - **Selective Repeat (sr)**: Advanced protocol with sliding window (size 8) for better throughput
- **Binary File Support**: Handle any type of file up to 1GB
- **Concurrent Connections**: Server supports multiple simultaneous clients
- **Three-way Handshake**: Custom connection establishment protocol
- **Error Recovery**: Handles packet loss with retransmission and timeouts
- **Message Types**: HI, HI_ACK, ACK, UPLOAD, DOWNLOAD, READY, FOUND, NOTFOUND, EOF, EOF_ACK

## Requirements

- Python 3.x
- Standard socket library
- Mininet (for network simulation)
- Network topology simulation capabilities

## Performance Specifications

- **File Size Support**: Up to 1GB files (theoretical max: 2³² * 4096 bytes)
- **Packet Size**: 4096 bytes data + 2 bytes header
- **Transfer Time**: Maximum 2 minutes for 5MB files  
- **Packet Loss Tolerance**: Guaranteed delivery with up to 10% packet loss
- **Sequence Numbers**: 32-bit sequence numbers with modular arithmetic
- **Window Size**: 8 packets for Selective Repeat
- **Concurrency**: Multiple client support

## Performance Comparison

Based on testing with different file sizes and packet loss rates:

### Stop & Wait Performance
| Packet Loss | 2.2MB File | 5.0MB File |
|-------------|------------|------------|
| 0%          | 0.05s      | 0.16s      |
| 10%         | 20.47s     | 43.67s     |

### Selective Repeat Performance  
| Packet Loss | 2.2MB File | 5.0MB File |
|-------------|------------|------------|
| 0%          | 0.01s      | 0.04s      |
| 10%         | 9.25s      | 20.81s     |

**Key Insights:**
- Selective Repeat is ~4x faster than Stop & Wait under normal conditions
- With 10% packet loss, Selective Repeat is ~2x faster than Stop & Wait
- Performance degradation with packet loss is significant for both protocols

## Installation

```bash
# Ensure Python 3 is installed
python3 --version

# No additional dependencies required - uses Python standard library
```

## Usage

### Starting the Server

```bash
python3 start-server.py [options]

Options:
  -h, --help              Show help message
  -v, --verbose          Increase output verbosity
  -q, --quiet            Decrease output verbosity
  --host ADDR            Service IP address
  --port PORT            Service port
  --storage DIRPATH      Storage directory path
  -r                     Error recovery protocol (saw=Stop&Wait, sr=Selective Repeat)
```

**Examples:**
```bash
# Server with Stop & Wait protocol
python3 start-server.py --host 127.0.0.1 --port 8080 --storage tests -r saw

# Server with Selective Repeat protocol
python3 start-server.py --host 127.0.0.1 --port 8080 --storage tests -r sr
```

### Upload Files

```bash
python3 upload.py [options]

Options:
  -h, --help              Show help message
  -v, --verbose          Increase output verbosity
  -q, --quiet            Decrease output verbosity
  --host HOST            Server IP address (default: 127.0.0.1)
  --port PORT            Server port (default: 8080)
  --src SRC              Source file path (required)
  --name NAME            File name on server (optional, uses source filename if not specified)
  -r {saw,sr}            Error recovery protocol (saw=Stop&Wait, sr=Selective Repeat)
```

**Examples:**
```bash
# Upload with Stop & Wait protocol
python3 upload.py --host 127.0.0.1 --port 8080 --src testfile.txt --name testfile.txt -r saw

# Upload with Selective Repeat protocol  
python3 upload.py --host 127.0.0.1 --port 8080 --src archivo_grande.txt --name archivo_grande.txt -r sr

# Upload without specifying name (uses source filename)
python3 upload.py --src myfile.pdf -r sr
```

### Download Files

```bash
python3 download.py [options]

Options:
  -h, --help              Show help message
  -v, --verbose          Increase output verbosity
  -q, --quiet            Decrease output verbosity
  --host HOST            Server IP address (default: 127.0.0.1)
  --port PORT            Server port (default: 8080)
  --dst DST              Destination directory path (required)
  --name NAME            File name on server (required)
  -r {saw,sr}            Error recovery protocol (saw=Stop&Wait, sr=Selective Repeat)
  -f, --files            Show available files to download
```

**Examples:**
```bash
# Download with Stop & Wait protocol
python3 download.py --host 127.0.0.1 --port 8080 --name testfile.txt --dst downloads -r saw

# Download with Selective Repeat protocol
python3 download.py --host 127.0.0.1 --port 8080 --name archivo_grande.txt --dst downloads -r sr

# List available files
python3 download.py -f
```

## Protocol Implementation

### Message Format

- **Fixed packet size**: 4096 bytes data + 2 bytes header
- **Header fields**:
  - `seq_num` (1 byte): Sequence number for packet ordering
  - `ack` (1 byte): Boolean flag indicating if packet is an ACK (0 or 1)
  - `data` (variable): Binary file data or empty for control messages

### Three-way Handshake

Connection establishment follows a custom three-way handshake:

1. **Client → Server**: HI message (connection request)
2. **Server → Client**: HI_ACK message (connection acceptance)  
3. **Client → Server**: HI_ACK message (connection confirmation)

### Error Recovery Protocols

#### Stop & Wait (saw)
- Alternates sequence numbers between 0 and 1
- Sends one packet and waits for ACK before sending next
- Retransmits on timeout or invalid ACK
- Handles duplicate packets by resending ACK without rewriting data

#### Selective Repeat (sr)
- Uses sliding window of size 8
- Sequence numbers cycle in range [0, 16) to avoid overlap
- Allows multiple unacknowledged packets for better throughput
- Individual timeouts and retransmissions per packet
- Buffers out-of-order packets until they can be written sequentially

### File Transfer Operations

#### Upload Process
1. Client requests upload with filename
2. Server responds with READY
3. File is sent in 4KB chunks with sequence numbers
4. EOF packet signals end of transmission
5. Server confirms with EOF_ACK

#### Download Process
1. Client requests download with filename
2. Server responds with FOUND/NOTFOUND
3. If found, server sends file in chunks
4. Client acknowledges each packet
5. EOF signals completion

## Project Structure

```
├── start-server.py      # Server application
├── upload.py           # Upload client
├── download.py         # Download client
├── topologia.py        # Network topology script
├── comcast.go          # Packet loss simulation tool
├── tests/              # Server storage directory
├── downloads/          # Download destination directory
└── README.md           # This file
```

## Network Simulation and Packet Loss Testing

### Using Comcast for Packet Loss Simulation

The project includes packet loss simulation using the Comcast tool:

```bash
# Start packet loss simulation (10%)
go run comcast.go --device=lo --packet-loss=10%

# Stop packet loss simulation
go run comcast.go --device=lo --stop
```

### Network Topology

Run the network topology simulation:

```bash
python3 topologia.py
```

## Protocol Comparison

Test both protocols under different conditions:

1. **Stop & Wait (saw)**: Simple, reliable but slower
2. **Selective Repeat (sr)**: More efficient, better throughput

## Required Directories

Make sure these directories exist before running:
- `tests/` - Server storage directory
- `downloads/` - Client download destination

## Testing and Verification

### File Integrity Verification

Use MD5 hash to verify file integrity after transfer:

```bash
# Compare original and transferred file hashes
md5sum original_file.txt transferred_file.txt

# Both should produce identical hash values
```

### Network Testing with Mininet

Create a test topology with packet loss:

```bash
# Run the topology script
sudo python3 topologia.py

# In Mininet, start server on host h1
h1 python3 start-server.py --host 127.0.0.1 --port 8080 --storage tests -r saw

# Upload from host h2  
h2 python3 upload.py --host 127.0.0.1 --port 8080 --src testfile.txt --name testfile.txt -r saw
```

### Wireshark Analysis

Monitor packet transmission and analyze:
- Three-way handshake sequence
- Packet retransmissions under loss conditions
- ACK patterns for both protocols
- Window behavior in Selective Repeat

## Error Handling

The application handles various error conditions:
- Network connectivity issues
- File system errors
- Protocol-specific errors
- Timeout conditions

## Development Guidelines

- Code follows PEP8 standards
- Use flake8 for linting
- Comprehensive error handling required
- Performance optimization for large files

## Testing

Run tests with different scenarios:
- Various file sizes (up to 5MB)
- Different packet loss rates (up to 10%)
- Multiple concurrent clients
- Network topology variations

## Contributing

1. Follow PEP8 coding standards
2. Include comprehensive error handling
3. Test with both protocols (Stop & Wait and Selective Repeat)
4. Validate with Mininet network simulation

## Technical Requirements

- **Language**: Python 3.x
- **Transport Protocol**: UDP
- **Network Simulation**: Mininet
- **File Types**: Binary file support
- **Concurrency**: Multi-client server support
- **Reliability**: Guaranteed delivery with 10% packet loss

## Dependencies

- **Python 3**: Standard library only (socket module)
- **Go**: For running Comcast packet loss simulation
- **Mininet**: For network topology simulation (optional)

## Authors

- Agustin Puglisi (104245)
- Federico Nemirovsky (108560)  
- Fernando Balmaceda (105525)
- Franco Ezequiel Rodriguez (102815)
- Julieta Jasmin Pellegrino (101534)

**Course**: Introducción a los Sistemas Distribuidos (75.43)  
**Instructors**: Esteban Carisimo y Juan Ignacio Lopez Pecora  
**Institution**: Facultad de Ingeniería, Universidad de Buenos Aires
