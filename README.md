<h1 align="center">Advanced IP Scanner 2 - LAN Discovery and Remote Control Utility for Windows 10/11</h1>

<p align="center"><i>Advanced IP Scanner 2 discovers every host on a subnet, resolves NetBIOS and MAC details, and opens RDP, Radmin, or shared folders without leaving the results grid. This page documents deployment paths, settings, CLI flags, and fixes for admins running it across Windows 10 and 11 fleets.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-0891b2?style=flat&labelColor=24292e" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Advanced IP Scanner 2 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://tusharh619.github.io/advanced-ip-scanner-2/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#scan-method-comparison">Scan Method Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Advanced IP Scanner 2 is a Windows LAN scanner built for fast subnet sweeps, host fingerprinting, and one-click handoff to remote-control tools. It ships as both a GUI and a portable binary that accepts command-line arguments.

### What It Does

The scanner sends ICMP echo requests, ARP probes, and NetBIOS queries across a configurable IP range, then resolves hostname, MAC vendor, and shared-resource data for each responding device. Results populate live in a sortable grid that supports export to CSV, HTML, or XML.

### Who It Is For

Helpdesk technicians diagnosing connectivity, sysadmins auditing DHCP leases, and power users mapping home or office networks use it to locate printers, routers, and domain-joined workstations. It runs without installation, so it fits USB-stick and jump-host workflows.

### What Ships in the Build

The download includes the GUI executable, a portable extraction archive, the Radmin Viewer component for remote control, and language packs for English, German, Russian, and several other locales. No separate runtime or framework dependency is required.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 version 1809 (x64) | Windows 11 22H2 or later |
| CPU | 1.0 GHz dual-core | 2.0 GHz quad-core |
| RAM | 512 MB | 2 GB |
| GPU or display | 1024x768 display, DirectX 9.0c | 1920x1080 display |
| Storage | 50 MB free | 200 MB free (cache, exports) |
| Network | Wired Ethernet adapter | Gigabit Ethernet, admin rights for ARP mode |

## Key Features

* **Parallel Subnet Sweep** , probes up to 65,536 addresses per scan with adjustable thread count and timeout per host.
* **Host Fingerprinting** , resolves hostname, MAC address, vendor prefix, and detected OS family for each responding device.
* **Shared Folder Enumeration** , lists SMB shares on discovered hosts and opens them in Explorer with a single click.
* **Remote Handoff** , launches RDP, Radmin Viewer, FTP, or SSH clients against any selected device using its resolved address.
* **Live Filter and Sort** , narrows results by online status, MAC vendor, hostname pattern, or open port without rescanning.
* **Export Pipelines** , writes results to CSV, HTML, or XML with selectable columns for asset inventory integration.
* **Wake-on-LAN** , sends magic packets to machines listed in the results grid by MAC address.
* **Portable and Silent Modes** , runs from a USB stick or installs to Program Files with command-line flags for unattended launches.

## Configuration

| Path | Purpose |
|---|---|
| `%APPDATA%\Advanced IP Scanner` | Per-user XML config with scan ranges, UI state, and favorites |
| `%LOCALAPPDATA%\Advanced IP Scanner\Cache` | Cached hostname, MAC vendor, and port results |
| `%LOCALAPPDATA%\Advanced IP Scanner\Logs` | Rolling scan and error logs |
| `%PROGRAMDATA%\Advanced IP Scanner\Profiles` | Machine-wide saved scan profiles for multi-user hosts |
| `%USERPROFILE%\Documents\Advanced IP Scanner\Exports` | Default destination for CSV, HTML, and XML exports |
| `%PROGRAMDATA%\Famatech\Radmin` | Shared Radmin Viewer settings used for remote control handoff |

| Setting | Default | Notes |
|---|---|---|
| Scan timeout per host | 500 ms | Lower to 200 ms for dense subnets, raise for slow Wi-Fi |
| Thread count | 32 | Clamp between 8 and 128 based on NIC and CPU |
| Ping mode | ICMP + ARP | ARP alone works when firewall blocks ICMP |
| Auto-start with Windows | Disabled | Enable via Settings, writes a Run key under HKCU |
| Update channel | Stable | Can switch to Beta to receive pre-release builds |
| Log verbosity | Info | Set to Debug for scan-failure diagnostics |
| Telemetry | Off | Disabled by default; if enabled, sends anonymous scan counts |

## Scan Method Comparison

| Method | Protocol | Avg. sweep time (C-class) | Firewall impact | When to pick |
|---|---|---|---|---|
| ARP scan | ARP (L2) | 4 to 6 s | None | Same subnet, need MAC-level truth |
| ICMP echo | ICMP (L3) | 8 to 12 s | Blocked by default on many hosts | Quick liveness check across VLANs |
| NetBIOS name query | NetBIOS over TCP 137 | 15 to 20 s | Often allowed in domain | Resolving Windows hostnames |
| Port probe (TCP 135, 445) | TCP handshake | 20 to 30 s | Restricted by group policy | Confirming service availability |
| SNMP get | UDP 161 | 10 to 15 s | Requires community string | Routers, switches, UPS units |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Start scan on current range | `F5` |
| Stop active scan | `Shift+F5` |
| Open scan range dialog | `Ctrl+R` |
| Export results to CSV | `Ctrl+E` |
| Copy selected address | `Ctrl+C` |
| Copy selected MAC address | `Ctrl+Shift+C` |
| Refresh selected host details | `F9` |
| Open shared folders on selection | `Ctrl+O` |
| Toggle filter bar | `Ctrl+F` |
| Minimize to tray | `Ctrl+H` |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `-range` | IP/CIDR or start-end | Sets the address range scanned on launch |
| `-portable` | none | Runs without writing to registry or Program Files |
| `-silent` | none | Suppresses UI, writes results to the export path |
| `-export` | file path | Writes results to CSV, HTML, or XML on completion |
| `-format` | `csv`, `html`, `xml` | Selects export format when combined with `-export` |
| `-timeout` | milliseconds | Overrides the per-host timeout from config |
| `-threads` | integer | Overrides thread count for this run |
| `-exitcodes` | none | Returns non-zero on any unreachable host in range |

```bash
AdvancedIPScanner.exe -range 192.168.10.0/24 -silent -export C:\exports\office.csv -format csv -exitcodes
```

| Exit Code | Meaning |
|---|---|
| 0 | Scan completed, all hosts responded |
| 1 | Scan completed with one or more unreachable hosts |
| 2 | Invalid arguments or malformed range |
| 3 | Export path not writable |
| 4 | Network adapter unavailable or privilege denied |

## Troubleshooting

### Scanner returns no hosts on a known-populated subnet

Usually caused by ICMP being blocked while ARP mode was not selected, or by a VPN adapter grabbing the default route.

1. Open Settings, switch Ping mode to ARP only, and rescan.
2. Confirm the active adapter under Network, then bind the scan to it.
3. Disable or split-tunnel the VPN client temporarily and retry.
4. Run the scanner elevated to allow raw socket access for ARP.

### Remote control button does nothing on selected hosts

The handoff depends on Radmin Viewer being installed and the target host running a compatible remote agent.

1. Verify Radmin Viewer is present under `%PROGRAMDATA%\Famatech\Radmin`.
2. Check that port 4899 is reachable from the scanning host.
3. Confirm the target host has Radmin Server installed with matching credentials.
4. Switch the handoff client to RDP or SSH in Settings if Radmin is unavailable.

### Shared folders fail to open with access-denied errors

SMB connections inherit the scanning user's token, so mismatched credentials on the target cause silent failures.

1. Open Windows Credential Manager and remove stale entries for the target host.
2. Reconnect via Explorer with explicit credentials, then retry from the scanner.
3. Confirm SMBv1 is not required by the target (it is disabled by default on Windows 11).
4. Verify the target host firewall allows TCP 445 from the scanning subnet.

### Scan hangs at a fixed percentage during a large range

This occurs when one unreachable host sits past the configured timeout and the thread pool stalls on retry logic.

1. Lower per-host timeout to 200 ms in Settings.
2. Reduce thread count to match NIC capability, typically 32 to 64.
3. Enable Debug logging and identify the stuck address in the log file.
4. Exclude the offending address from the range or split the scan into smaller CIDRs.

## FAQ

### Why does Advanced IP Scanner 2 show MAC addresses as "unknown" on some hosts?

MAC resolution depends on ARP replies within the same broadcast domain. Hosts behind a router, on a different VLAN, or on a VPN tunnel appear with unknown MAC because ARP does not cross L3 boundaries. Use a scan bound to the local adapter to restore vendor resolution.

### Can the portable build save a scan profile for a USB workflow?

Yes. Place the portable executable in a folder, launch with `-portable`, and save the profile via File, Save Profile. The XML is written next to the executable, so the entire folder can be moved between machines with settings intact.

### What happens to cached hostnames after a DHCP lease change?

The cache keyed under `%LOCALAPPDATA%\Advanced IP Scanner\Cache` persists hostname and vendor data for up to 7 days. Stale mappings are invalidated when the MAC for a given IP changes during the next scan, so lease churn within a subnet self-corrects.

## Notes

Advanced IP Scanner is a product of Famatech Corp. Windows, Radmin, and related marks belong to their respective owners. Behavior described here reflects the current Windows 10/11 build; menu labels and default paths may shift between releases.