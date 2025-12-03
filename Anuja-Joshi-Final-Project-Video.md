### **Overview**

This page summarizes my contribution to the Compressed Virtual Block Device (cvbd) Final Project for AESD.
My work focused entirely on the user-space TCP/IP client–server applications responsible for transferring compressed data and metadata between Raspberry Pi 1 and Raspberry Pi 2. I implemented all socket communication, multithreaded file handling, metadata packaging, SHA-256 verification, and the logic required on the server side to receive files, reconstruct block data, and trigger decompression.

---

### **## The video demonstrates:**

-Loading the cvbd kernel module and creating /dev/compblk0.

-A brief about block_device_operations.

-That read/write do not go through file ops but come from the Linux block layer.

-Compression on write and decompression on read inside the block driver.

-Client file input and server output file verification in the end-to-end demo.

---

### **Challenges**

## **My most difficult challenges were:**

-Implementing a reliable TCP transfer pipeline for large files without corruption.

-Ensuring correct ordering of sending compressed data first and metadata second.

-Parsing metadata correctly on RPi-2 to map block offsets and lengths.

-Coordinating the multi-threaded file processing logic and managing synchronization.

---

### **Lessons Learned**

-How to design robust networked applications using sockets and reliable I/O loops.

-How SHA-256 hashing can be used for verifying end-to-end data integrity.

-The importance of careful metadata handling to avoid mismatches during decompression.