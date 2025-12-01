# Project Overview

# Overview:
The Compressed Virtual Block Device Driver project aims to design and implement a Linux kernel-level block driver that performs data compression and decompression entirely in kernel space using the LZO algorithm. The driver provides a standard block-device interface to user-space applications, allowing reads and writes where all written data is compressed before being stored in memory.

In this setup, RPI-1 acts as the client node, receiving write data from user space, compressing it in the kernel using LZO, and temporarily storing it in RAM. The compressed data is then sent over TCP/IP to RPI-2, the server node. The server receives the compressed data, decompresses it in kernel space using the same LZO interface, and exposes the restored data to user-space applications for reading.


### Motivation:
The motivation behind this project is to understand how Linux block drivers operate at the kernel level—how they manage request queues, memory, and I/O flow between user and kernel space. By integrating LZO compression directly into the block-layer read/write path, we implemented a simplified ZRAM-like design that compresses data before storing it, reducing both memory usage and the number of bytes sent over TCP/IP. This work provides hands-on experience in block-device architecture, kernel-space data processing, and user–kernel interfacing.


### Project Goals


-Design and implement a Linux kernel-level block device driver that performs in-kernel compression and decompression using the LZO algorithm.

-Expose a standard block-device interface where all write requests are compressed before being stored in RAM, and all read requests return fully decompressed data to user space.

-Create a client–server architecture where RPI-1 compresses incoming write data in kernel space and transmits the compressed blocks over TCP/IP to RPI-2.

-Implement kernel-space decompression on RPI-2, restoring compressed data received over the network and exposing it through a block device for user-space reads.

-Demonstrate an end-to-end compressed block storage pipeline across two devices by integrating compression, networking, and block-driver operations into a unified system.

---

## Block Diagram

<img width="1270" height="855" alt="image" src="https://github.com/user-attachments/assets/aaf0689e-f513-44d5-8919-17146bee8aac" />

---

## Target Build System
Buildroot

---

## Hardware Platform
2 x Raspberry Pi 4

---

## Open-Source Projects Used:
We plan to use the open-source LZO compression library to handle data compression and decompression in our kernel driver. This component is open-source component and is available through Buildroot, which we will use to build the kernel, toolchain, and needed packages for our project.
[link for LZO](https://docs.kernel.org/staging/lzo.html)

---

## Previously Discussed Content:
We plan to use the aesdsocket assignment as a reference to design our own TCP/IP socket communication between the two Raspberry Pis. This will help us in setting up sockets, handling data transfer between a client and a server, and managing communication flow.

---

## New Content:
We have discussed block drivers in class but have not implemented them in any previous assignments. In this project, we plan to apply those concepts by writing a Linux block driver that performs data compression and decompression. 

---

## Shared Material
N/A

---

## Source Code Organization
- [Buildroot Repository](https://github.com/cu-ecen-aeld/final-project-anjo6767)
- [Application code Repository](https://github.com/cu-ecen-aeld/final-project-vaishnavijadhav19)

---

## Group Overview
- Anuja Joshi: Buildroot setup, TCP/IP socket client/server, data transfer flow, integration testing
- Vaishnavi Jadhav: Buildroot setup, block driver skeleton and read/write, LZO compression
- Both: Testing, performance evaluation, documentation and final demo

---

## Team project members
- **Anuja Joshi**  
- **Vaishnavi Jadhav**

---


## Current Project Status

The block driver and user-space client/server applications are fully implemented and tested on x86. We have also built a Buildroot-based ARM64 Linux image with the integrated driver. The only remaining step is testing the setup on the Raspberry Pi, which was delayed in Sprint 3 due to SD card flashing issues. All core development—driver code, networking flow, and Buildroot integration—is complete and ready for deployment once the flashing issue is resolved.

---

## Future Work

Test the full system on Raspberry Pi devices, including loading the driver, running the client–server setup, and validating compression/decompression across both boards.

Resolve the SD card flashing issue that prevented Raspberry Pi testing in Sprint 3.

Perform final verification of system behavior on ARM64 hardware, including throughput, compression ratio, and stability tests.

---

## Schedule Page
[Schedule Page](https://github.com/users/vaishnavijadhav19/projects/1/views/1)




