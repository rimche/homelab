# Fedora on a Dell Latitude 5520

**Status:** In progress

## Goal
Set up a used business laptop as a portable Linux
workstation and VM host for my homelab.

## Setup
- Dell Latitude 5520, i7-1185G7, 16GB RAM, 256GB SSD
- Fedora Workstation 45, full disk encryption

## Problem
The installer USB failed its media check at boot
(checkisomd5 service failed).

## What I checked
- Compared the ISO's SHA256 hash with Fedora's official
  one. They matched, so the download was good.
- That left the USB write, the stick or the laptop.

## Fix
Rewrote the USB from the same ISO.

## Result
Successful install on 2nd attempt.