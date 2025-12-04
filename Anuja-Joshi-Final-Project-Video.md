### **Overview**

This page provide's an overview of Anuja Joshi's contribution to the AESD Final Project

My work focused entirely on the user-space TCP/IP client–server applications responsible for transferring compressed data and metadata between Raspberry Pi 1(client) and Raspberry Pi 2(server). I implemented all socket communication, multithreaded file handling, metadata packaging, SHA-256 verification, and the logic required on the server side to receive files, reconstruct block data, and trigger decompression.

---

## VIDEO OUTLINE:

[Demo link](https://drive.google.com/drive/folders/1qCVeo5ZMPW9tO8gV433sjWWsbiQeDdD2)

---

### **The video demonstrates:**

- Introduction to the project architecture and the two-Raspberry-Pi compression–decompression workflow.

- Explain the userspace write/read flow to the kernel block driver and how compression/decompression occurs in kernel space.

- Loading the kernel modules on both RPI-1 and RPI-2 and creation of the /dev/compblk0 device.

- Execution of userspace client/server programs, including TCP/IP file transfer and SHA-256 computation.

- Live demonstration of file processing: compression logs, compressed file sizes, transmitted files, and reconstructed output on RPI-2.

- Explanation of metadata file structure and final SHA-256 verification confirming correct end-to-end reconstruction.

---

### **Challenges**

#### **My most difficult challenges were:**

- Parsing metadata correctly on RPi-2 to map block offsets and lengths.

- Implementing a reliable TCP transfer pipeline for large files without corruption.

- Ensuring correct ordering of sending compressed data first and metadata second.

- Coordinating the multi-threaded file processing logic and managing synchronization.

---

### **Lessons Learned**

- How to design robust networked applications using sockets and reliable I/O loops.

- How SHA-256 hashing can be used for verifying end-to-end data integrity.

- How userspace interacts with kernel-space through custom block drivers and IOCTL interfaces.

- The importance of careful metadata handling to avoid mismatches during decompression.