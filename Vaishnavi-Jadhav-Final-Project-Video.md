### **Overview**

This page summarizes my contribution to the Compressed Virtual Block Device (cvbd) Final Project for AESD.

My work centered on implementing the Linux kernel block device driver. I developed the driver’s initialization flow, gendisk setup, blk-mq request queue, and complete read/write handling. I also integrated LZO compression inside the write path, managed metadata and offsets for storing compressed blocks, and implemented the corresponding decompression logic in the read path. Most of my effort went into ensuring correct interaction with the block layer, debugging BIO/sector behavior, validating memory safety, and guaranteeing that data read from the device matches the original uncompressed content.

---
### **VIDEO OUTLINE:**

## VIDEO LINK: https://drive.google.com/drive/folders/1c-dwHOt1DCn81XnXlMl6yzm4VoqchZiV
### **The video demonstrates:**

-Loading the cvbd kernel module and creating /dev/compblk0.

-A brief about block_device_operations.

-That read/write do not go through file ops but come from the Linux block layer.

-Compression on write and decompression on read inside the block driver.

-Client file input and server output file verification in the end-to-end demo.

---

### **Challenges**

## **My most difficult challenges were:**

-Handling write requests correctly inside the block driver and storing compressed data safely.

-Ensuring accurate metadata mapping for reads, since decompression on RPi-2 depended on correct offsets and lengths.

-Dealing with Linux kernel version mismatches, which made it difficult to compile the .ko module and build a working Buildroot image.

---

### **Lessons Learned**

-The most important topics I learned from this project were:

-The importance of correct memory management in the kernel—allocating, freeing, and cleaning up every buffer or structure created.

-Managing time effectively and organizing the workflow, especially when debugging kernel modules, Buildroot builds, and cross-compilation issues.
