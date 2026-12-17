# Angry IP Scanner — Network Discovery and Asset Inventory

**Hands-on cybersecurity and IT administration lab | December 17, 2026**

## Project overview

I explored how Angry IP Scanner can independently identify responsive network hosts without prior knowledge of each device's address. I compared discovery results on my authorized home Wi-Fi network and my own isolated VirtualBox lab, investigated missing hosts, and validated virtual network configurations across multiple operating systems.

## Lab environment and scope

- Windows 11 Pro physical host
- Angry IP Scanner 3.12.2 (Windows installer)
- Oracle VirtualBox guests: Kali Linux, Ubuntu, Windows 10 and Android 9
- Kali Linux in Windows Subsystem for Linux (WSL) for comparison
- Authorized personal networks and virtual machines only

## Software setup and portability

I obtained Angry IP Scanner from its official publisher and installed it for my Windows user account. I also explored the standalone executable option. A standalone application can be useful for temporary troubleshooting and portable IT toolkits because it does not require a conventional installation. It may still require a compatible runtime and appropriate permissions. The installer, not the standalone executable, was used in this lab.

## 1. Investigating the initial discovery result

The first discovery run returned only one responding host. I expected several devices on my home network, so I examined network adapter information from Windows and Kali WSL rather than treating one response as a complete device inventory.

| Adapter | Network role | Subnet mask |
| --- | --- | --- |
| Windows Ethernet 3 | VirtualBox host-only | /24 |
| Windows Wi-Fi 2 | Physical Wi-Fi | /24 |
| Windows vEthernet (WSL) | Separate WSL virtual network | /20 |

The initial discovery occurred on the VirtualBox network, not the physical Wi-Fi network. This demonstrated the importance of differentiating the network interface and scope from the physical computer itself.

## 2. Physical network discovery

After identifying my physical Wi-Fi network, I observed three responding hosts across the subnet without supplying a list of individual devices. The results included my Windows computer and two devices with TP-Link vendor information; one was the default gateway, while the exact role of the other was not independently confirmed.

![Physical Wi-Fi discovery — three responses, identifiers redacted](01-physical-network-discovery.webp)

A responsive host count is not the same as a complete count of connected devices. Sleeping systems, guest isolation, firewall behavior and network boundaries can affect visibility.

## 3. Virtual network design

To compare virtual and physical environments, I retained the existing NAT or NAT Network adapter and added a separate host-only adapter where appropriate. The host-only network provides a private communication path between the physical host and connected guests; the existing NAT path remains separate. This is not a guarantee of internet connectivity or absolute isolation, and I did not test forwarding behavior.

![Host-only adapter configuration](02-host-only-adapter.webp)

The Kali Linux VM showed two active Ethernet interfaces with assigned addresses: one for its existing NAT Network and one for the host-only lab.

![Kali Linux network interface validation](03-kali-network-validation.webp)

## 4. Root cause analysis — Ubuntu

Ubuntu was powered on but was initially visible only on its NAT interface. Its network output showed no second host-only interface.

![Ubuntu before the additional adapter was configured](04-ubuntu-before.webp)

After correcting the configuration, the Ubuntu guest showed a second active Ethernet interface and a dynamically assigned host-only address. The original NAT address was unchanged. A later discovery result included Ubuntu.

![Ubuntu after correction — two active interfaces](05-ubuntu-after.webp)

This demonstrates the difference between system availability and network visibility and the value of before-and-after evidence.

## 5. Multi-platform lab and validation

I ran Kali Linux, Ubuntu, Windows 10 and Android 9 in VirtualBox for the multi-platform comparison.

![Four virtual machines running](06-multi-platform-lab.webp)

Windows 10 was initially in a saved state, restricting virtual hardware changes. I resumed the guest and shut it down before configuring its additional adapter. Its subsequent network configuration showed two interfaces, a NAT gateway and a separate host-only address.

![Windows 10 guest network validation](07-windows-network-validation.webp)

Android 9 displayed a connected VirtWifi interface. Its specific host-only IP was not independently verified; the suspected host remains provisional.

![Android virtual network status](09-android-network-status.webp)

## 6. Final virtual network discovery

The final observation showed six responding addresses in the virtual lab, compared with one in the initial observation.

![Final result — six responsive hosts, private identifiers redacted](08-final-virtual-network-discovery.webp)

| Observation | Responding addresses |
| --- | ---: |
| Initial virtual network discovery | 1 |
| Physical Wi-Fi discovery | 3 |
| Virtual network after Kali configuration | 3 |
| Virtual network after Ubuntu configuration | 4 |
| Final virtual network observation | 6 |

The physical and virtual observations represent different networks, not a combined unique-device count.

| Lab asset | Identification status |
| --- | --- |
| Physical Windows host | Confirmed |
| Kali Linux guest | Confirmed |
| Ubuntu guest | Confirmed |
| Windows 10 guest | Confirmed |
| Android 9 guest | Likely match; IP association unverified |
| Additional virtual component | Unverified; possibly virtual DHCP infrastructure |

## Real-world professional applications

- **SOC analyst:** Compare observed assets with an approved inventory; investigate unexpected devices and gaps without assuming unfamiliar hosts are malicious.
- **Network administrator:** Support inventory accuracy, network segmentation and configuration validation.
- **IT support:** Troubleshoot missing interfaces, incorrect network selection and connectivity issues systematically.
- **System administrator:** Verify expected systems and document changes with before-and-after evidence.

## Key lessons and limitations

- Multiple interfaces on one computer can represent distinct physical and virtual networks.
- A /24 IPv4 subnet has 256 addresses, of which 254 are ordinarily usable host addresses.
- A running virtual machine is not necessarily reachable on the selected network.
- Vendor information and a responding address alone do not establish operating system identity or device ownership.
- Discovery produces a point-in-time observation, not proof of complete network inventory or a vulnerability.
- Keep legacy guests isolated from unnecessary internet access and retain security protections.

## Privacy and responsible use

This project documents my own authorized lab. The public screenshots have been cropped and redacted to remove full private IP addresses, personal hostnames, user identifiers, MAC addresses and sensitive service details. Virtual host suffixes and non-identifying interface information are retained for evidence correlation. Minor typing mistakes and redundant screenshots are excluded. No third-party network testing is demonstrated.

**Status:** Lab completed. Android and the additional virtual component remain explicitly unverified rather than being presented as confirmed devices.
