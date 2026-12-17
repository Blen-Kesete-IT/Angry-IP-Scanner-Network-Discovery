# Angry IP Scanner — Network Discovery and Asset Inventory

## Project Overview

This cybersecurity and IT administration lab explores how Angry IP Scanner can help identify responsive network hosts and support network asset inventory and troubleshooting in an authorized lab environment.

The central question is: **What devices are on my network, and how many IP addresses are currently in use?**

## Lab Objectives

- Understand the purpose of host discovery.
- Identify and document responsive hosts within an authorized network.
- Interpret available IP address and hostname information.
- Understand the difference between available IP addresses and responsive devices.
- Explore the benefits of portable, standalone software in IT administration.

## Why Use a Standalone Executable?

A standalone executable allows a compatible application to be used without a conventional installation. This can be useful in temporary lab environments and for IT professionals who need portable troubleshooting utilities.

Benefits include:

- Reduced permanent changes to the operating system.
- Convenience in temporary virtual machine environments.
- Portability between compatible systems.

Standalone does not necessarily mean dependency-free; the application may still require a supported runtime and appropriate permissions. Software should be obtained from the official publisher or another approved source.

## Real-World IT and Cybersecurity Applications

Network administrators use host discovery information to maintain asset inventories, verify expected devices, investigate connectivity issues, and recognize unfamiliar devices that may require further review. Discovery results should be compared with authorized inventory records and are not proof that a device is malicious.

## Hands-On Lab — December 17, 2026

### Software setup

I downloaded Angry IP Scanner 3.12.2 from the official website and used the Windows installer on Windows 11 Pro. I selected installation for my current user account. Although I explored the standalone executable option, I used the installer for this lab.

### Initial discovery result

My first completed discovery run showed one responsive host on a private /24 subnet. The host matched my Windows computer's virtual network adapter. I expected to see several devices connected to my home network, so I investigated the discrepancy rather than assuming that only one device was connected.

### Network adapter identification and troubleshooting

I compared the Windows network configuration output with the interface information from my Kali Linux WSL environment. I identified three distinct networks on the same physical computer.

| Observed adapter | Network role | Subnet | Default gateway |
| --- | --- | --- | --- |
| Ethernet 3 | VirtualBox host-only network (inferred from configuration) | /24 — 255.255.255.0 | Not listed |
| Wi-Fi 2 | Physical home Wi-Fi | /24 — 255.255.255.0 | Present |
| vEthernet (WSL) | WSL virtual network | /20 — 255.255.240.0 | Not listed |

Disconnected Ethernet, wireless virtual, and Bluetooth adapters were also present.

The results explained the mismatch: the original discovery result concerned a VirtualBox subnet, not the physical Wi-Fi network or the separate WSL environment. Kali's interface configuration showed an active interface on a different private subnet.

### Findings and validation status

| Observation | Result |
| --- | --- |
| Responsive hosts on the initial virtual subnet | 1 |
| Expected home network devices | At least 4, based on my observation; not yet independently verified |
| Physical Wi-Fi device inventory | Pending router inventory comparison |
| WSL network configuration | Separate virtual subnet confirmed |

**Lesson learned:** Multiple network adapters can exist on one computer. Host discovery results must be interpreted in the context of the selected network, and a responsive-host count is not the same as a complete device inventory.

**Privacy note:** The exact private IP addresses, gateway address, IPv6 identifiers, and device names have been omitted from this public documentation. Screenshots will be included only after privacy review.

**Status:** In progress. The initial discovery and network adapter comparison are documented; home network inventory validation remains pending.

A discovery result is a point-in-time observation. Devices may be offline, filter discovery traffic, or otherwise not respond, so the number of responsive hosts is not necessarily the total number of devices present.

For public documentation, screenshots and results will be reviewed to remove private device identifiers, internal network details, and other sensitive information.

## Skills and Learning Goals

- Network fundamentals
- Network asset inventory
- Host identification
- IT troubleshooting
- Security documentation
- Responsible use of network administration utilities

## Scope

This project is intended for educational use on networks that I own or have explicit authorization to assess.

