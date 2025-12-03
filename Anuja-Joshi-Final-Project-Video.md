### **Overview**

This page summarizes my contribution to the Compressed Virtual Block Device (cvbd) Final Project for AESD.
My work focused entirely on the user-space TCP/IP client–server applications responsible for transferring compressed data and metadata between Raspberry Pi 1(client) and Raspberry Pi 2(server). I implemented all socket communication, multithreaded file handling, metadata packaging, SHA-256 verification, and the logic required on the server side to receive files, reconstruct block data, and trigger decompression.

---

## VIDEO OUTLINE:

[Demo link](https://drive.google.com/drive/folders/1qCVeo5ZMPW9tO8gV433sjWWsbiQeDdD2)

---

### **The video demonstrates:**

- Introduce the project architecture and the two-Raspberry-Pi compression–decompression workflow.

- Explain the userspace write/read flow to the kernel block driver and how compression/decompression occurs in kernel space.

- Demonstrate loading the kernel modules and creating /dev/compblk0 on both client and server.

- Show the input file directory, generated compressed (_rx) files, metadata files, and final output files.

- Walk through client-side and server-side logs for file processing, TCP transfer, block reconstruction, and decompression.

- Explain the metadata file structure and show final SHA-256 verification between original and reconstructed output.

---

### **Challenges**

#### **My most difficult challenges were:**

- Implementing a reliable TCP transfer pipeline for large files without corruption.

- Ensuring correct ordering of sending compressed data first and metadata second.

- Parsing metadata correctly on RPi-2 to map block offsets and lengths.

- Coordinating the multi-threaded file processing logic and managing synchronization.

---

### **Lessons Learned**

- How to design robust networked applications using sockets and reliable I/O loops.

- How SHA-256 hashing can be used for verifying end-to-end data integrity.

- The importance of careful metadata handling to avoid mismatches during decompression.