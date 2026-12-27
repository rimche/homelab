# Kali and TryHackMe Setup

**Status:** COMPLETE

## Goal
Set up a Kali Linux VM to practice security skills on TryHackMe.

## Setup
- Host: Windows PC, Ryzen 7 3700X, 16GB RAM
- Software: VirtualBox 7.2.24
- VM: Kali Linux, 4 CPU cores, 4GB RAM, NAT network

## Steps
1. Install, setup, and configure VirtualBox and Kali VM
2. Update the fresh Kali box 
3. Download THM OpenVPN config file and configure VPN

## VM configuration
![VirtualBox settings for the Kali VM](boxconfig.png)

## Result
Kali connects to TryHackMe over OpenVPN. The log shows
"Initialization Sequence Completed," and the VM received an address on tun0.
![OpenVPN connected](VPNconnected.png)