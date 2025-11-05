# Project Overview

# Overview:
The project, Compressed Virtual Block Device(cvbd), aims to design and implement a Linux kernel level block driver that performs data compression using the LZ4 algorithm. The driver provides a standard block device interface to user space applications, allowing read and write operations where written data to the device is compressed before being stored in memory. In this setup, the RPI-1 acts as the client node that is taking write data from the user and compressing it using the LZ4 algorithm and storing it temporarily in RAM. The compressed data is then transmitted over a UDP to RPI-2, which is a server node. The server receives the compressed data, decompresses it and then using the same kernel LZ4 interface, and exposes it for reading. This design demonstrates an end-to-end compressed data transfer and storage pipeline between embedded Linux systems.


### Motivation:
The motivation behind this project is to understand how data compression can improve memory usage, storage efficiency, and data transfer performance in embedded Linux systems. By using the LZ4 algorithm, our driver shows how compression can be applied at the block layer to save space and reduce transfer time without adding much CPU overhead. The project also gives practical experience in kernel development, memory management, I/O operations, and network data handling between two devices.
From a system point of view, the Compressed Virtual Block Device (cvbd) acts as a virtual RAM-based disk that compresses data before storing it and can also send this compressed data over a UDP connection to another Raspberry Pi. The second Raspberry Pi receives and decompresses the data for reading. This setup helps in learning how compression can be used effectively for efficient data storage and transfer.


### Project Goals
- Implement a Linux block device driver that compresses and decompresses data using LZ4.
- Use UDP communication to send compressed data from one RPI-1(client) to another RPI-2(server).
- Integrate the driver into a Buildroot based Linux system for the Raspberry Pi 4.
- Add IOCTL controls for runtime configuration and viewing statistics.
- Measure and compare performance in terms of throughput, compression ratio, and CPU usage.

---

## Block Diagram
<img width="773" height="292" alt="block_dia" src="https://github.com/user-attachments/assets/154afaa1-c380-4a5b-a4d0-f75c1d17017e" />

---

## Target Build System
Buildroot

---

## Hardware Platform
2 x Raspberry Pi 4

---

## Open-Source Projects Used:
We plan to use the open-source LZ4 compression library to handle data compression and decompression in our kernel driver. We will also use the Linux UDP networking stack to send the compressed data from one Raspberry Pi to another. Both of these open-source components are available through Buildroot, which we will use to build the kernel, toolchain, and needed user-space packages for our project.
[link for LZ4](https://lz4.org/)

---

## Previously Discussed Content:
We plan to use the aesdsocket assignment as a reference to design our own UDP socket communication between the two Raspberry Pis. This will help us in setting up sockets, handling data transfer between a client and a server, and managing communication flow.

---

## New Content:
We have discussed block drivers in class but have not implemented them in any previous assignments. In this project, we plan to apply those concepts by writing a Linux block driver that performs data compression and decompression. The use of UDP socket communication between two Raspberry Pis will be new content for us.

---

## Shared Material
N/A

---

## Source Code Organization
- [Buildroot Repository](https://github.com/cu-ecen-aeld/final-project-anjo6767)
- [Application code Repository](https://github.com/cu-ecen-aeld/final-project-vaishnavijadhav19)

---

## Group Overview
- Anuja Joshi: Buildroot setup, UDP socket client/server, data transfer flow, integration testing
- Vaishnavi Jadhav: Buildroot setup, block driver skeleton and read/write, LZ4 compression
- Both: Testing, performance evaluation, documentation and final demo

---

## Team project members
- **Anuja Joshi**  
- **Vaishnavi Jadhav**

---

## Schedule Page
[Schedule Page](https://github.com/users/vaishnavijadhav19/projects/1/views/1?visibleFields=%5B%22Title%22%2C%22Status%22%2C%22Assignees%22%5D)




