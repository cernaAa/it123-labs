# Week 2: Ubuntu Server Installation Notes

## Virtual Machine Configuration
* **OS:** Ubuntu Server 26.04 LTS (64-bit)
* **RAM:** 2048 MB
* **CPU:** 2 Cores
* **Storage:** 30 GB (Dynamically allocated VDI)
* **Network:** [Type "Bridged Adapter" or "NAT" depending on what you chose]

## Installation Steps Taken
1. Created a new Linux Virtual Machine in VirtualBox and attached the Ubuntu Server ISO file.
2. Ran the installation wizard and selected the option to install the OpenSSH Server.
3. **Troubleshooting Note:** The lab guide requested the username `admin`, but the Ubuntu installer blocked it as a reserved system name. I created the username `adminuser` instead.
4. Completed the installation, rebooted, and logged in successfully via the command line.
5. Created a VirtualBox snapshot named "Clean Install - Ubuntu Server".
6. **Instructor Directive:** Skipped the Windows Server installation entirely as verbally instructed in class.