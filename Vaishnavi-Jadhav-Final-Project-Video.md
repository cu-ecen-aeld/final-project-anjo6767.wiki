## Overview

This page provides an overview of Vaishnavi Jadhav’s contribution to the AESD Final Project.

1. Implemented the Linux kernel block device driver core.

2. Developed the driver initialization flow and gendisk setup.

3. Configured the blk-mq request queue with full read/write handling.

4. Added IOCTL support for exporting compressed data and metadata on the client side and importing them back into the block device on the server side.

5. Integrated LZO compression in the write path.

6. Managed metadata and offsets for compressed block storage.

7. Implemented decompression logic in the read path.

---
## VIDEO OUTLINE:

VIDEO LINK: https://drive.google.com/drive/folders/1c-dwHOt1DCn81XnXlMl6yzm4VoqchZiV

### The video demonstrates:

* Loading main.ko.zx and verifying /dev/compblk0

* Overview of gendisk, blk-mq, and block layer request handling

* JPG and text file workflow from client to server.

* Input, output and compressed files size verification.

---

## Challenges

### My most difficult challenges were:

1. Ensuring the compressed block metadata always matched the actual stored data, since even a small mismatch caused decompression failures.

2. Debugging memory allocation issues in kernel space, which at times caused kernel crashes and made identifying the source of the problem difficult.

3. Dealing with Linux kernel version mismatches, where Buildroot only offered kernels up to 6.6 while our RPi was running 6.12, causing module build failures and difficulty generating a compatible Buildroot image.

---

## Lessons Learned

1. The importance of careful memory management in kernel space—allocating, freeing, and handling buffers correctly to avoid crashes.

2. A deeper understanding of how the Linux block layer, gendisk, and blk-mq interact to handle read/write requests, including how BIOs and their bio_vec segments map user-space buffers into sector-level operations for the driver.

3. Improved debugging by using dmesg to trace kernel-side issues and strace to observe user-space system calls, helping identify errors across both layers of the project.
