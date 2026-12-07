# Advent of Networking · Day 6 Side Quest

## The Snowflix Problem

A guest in Room 206 reported that `snowflix.tv` asked for her password. Room 203 opened the expected Snowflix site without asking for credentials. The investigation traced the difference to an unauthorized DHCP and DNS service on the guest network.

> **Scope:** This write-up documents the simulated Advent of Networking lab. It does not include any captured password or flag value. Do not publish real credentials or another person’s submitted data.

## What was going on

Room 206 received both DHCP and DNS configuration from `10.0.20.2`. That host resolved `snowflix.tv` to itself and served a sign-in page. The page’s `readme.txt` disclosed that the portal kit stored submitted email addresses and passwords in a file under the `kit` user’s home directory.

The host’s MAC address, `00-e0-4c-36-8a-5f`, was learned on `SW-FLOOR3` port `Fa0/14`, an active access port in guest VLAN 20. That identifies the switch connection to contain.

## Network path

```mermaid
flowchart LR
    PC206[Room-206 PC\n10.0.20.150]
    Rogue[Rogue portal / DHCP / DNS\n10.0.20.2\nMAC 00-e0-4c-36-8a-5f]
    Floor3[SW-FLOOR3\nFa0/14 · VLAN 20]
    Core[SW-CORE]
    SRV[SRV-NET\n10.0.30.10\nLegitimate DHCP / DNS]
    PC203[Room-203 PC]

    PC206 -. DHCP and DNS from rogue .-> Rogue
    Rogue ---|MAC learned on Fa0/14| Floor3
    Floor3 --> Core
    Core --> SRV
    PC203 -. DNS query .-> SRV
```

The diagram summarizes the evidence gathered in the lab. It does not imply that the rogue server connects directly to Room 206; the MAC table places it on the switch port shown.

## Evidence

### 1. Compare DNS answers

Room 203 queried the hotel DNS server and received the expected address:

```text
Server:  incident.ho
Address: 10.0.30.10

Name:    snowflix.tv
Address: 198.51.100.10
```

Room 206 instead queried the address returned by its own DHCP configuration:

```text
Server:  snowflix.tv
Address: 10.0.20.2

Name:    snowflix.tv
Address: 10.0.20.2
```

This showed that Room 206 was being directed to a host on the guest subnet, while Room 203 resolved to `198.51.100.10`.

### 2. Check Room 206’s automatic settings

Run this on the Room-206 PC:

```text
ipconfig /all
```

The PC showed DHCP enabled and listed `10.0.20.2` as both the DHCP server and DNS server. Its address was `10.0.20.150/24`, with default gateway `10.0.20.1`.

After renewing the lease and flushing the resolver cache, `ipconfig /all` still listed `10.0.20.2`. That confirms the rogue configuration remained available during the renewal. It does not prove which server answered first.

### 3. Map the rogue IP to a MAC address

On Room 206, run:

```text
arp -a
```

The ARP table contained:

```text
10.0.20.2    00-e0-4c-36-8a-5f    dynamic
```

### 4. Trace the MAC through the switches

On the switches, search the MAC address table:

```text
enable
show mac address-table
```

Follow the listed port across uplinks until the MAC appears on an access port. On `SW-FLOOR3`, the target appeared on `Fa0/14` in VLAN 20.

Confirm the port state and configuration:

```text
show interfaces status
show running-config interface fa0/14
```

The lab reported `Fa0/14` as connected and configured as an access port in VLAN 20. CDP identified the switch uplink, not the endpoint attached to `Fa0/14`.

### 5. Read the portal’s own instructions

From Room 206, open:

```text
http://10.0.20.2/readme.txt
```

The readme described the portal as a sign-in kit and said it stored each submitted email and password in a file under the `kit` user’s home directory. It also provided SSH access details. Use those details within the lab to inspect the account’s home directory and locate the submission record.

## Containment and recovery

The last confirmed lab output still showed `10.0.20.2` as Room 206’s DHCP and DNS server. The steps below are the recovery procedure; verify each result in the lab rather than assuming the incident is fixed.

### 1. Isolate the identified access port

On `SW-FLOOR3`, disable the confirmed rogue connection:

```text
enable
configure terminal
interface fa0/14
shutdown
end
show interfaces status
```

Confirm that `Fa0/14` is no longer connected or is administratively down. In a real environment, preserve evidence and follow the organization’s incident-response process before removing or powering off equipment.

### 2. Renew Room 206’s lease

On Room 206, keep DHCP enabled and request a fresh configuration:

```text
ipconfig /release
ipconfig /renew
ipconfig /all
```

The PCs should obtain their settings automatically. Do not assign a static DNS server or IP address to bypass the problem.

Check that the renewed configuration comes from the authorized service. The quest identifies `SRV-NET` at `10.0.30.10` as the legitimate DHCP and DNS server. If the rogue port is isolated but the client cannot obtain a valid lease, check the router’s DHCP relay path and the authorized DHCP scope for `10.0.20.0/24`.

### 3. Clear cached DNS and verify the site

After confirming the client has a valid lease:

```text
ipconfig /flushdns
nslookup snowflix.tv
```

Compare the DNS server and answer with Room 203. The lookup should no longer resolve `snowflix.tv` to `10.0.20.2`. Then open the site in Room 206 and confirm the fake sign-in page no longer appears.

## Flags and completion record

- **Flag 1:** The readme points to saved portal submissions in the `kit` user’s home directory. Retrieve the flag from the lab’s evidence file and record it locally. It is intentionally not reproduced in this README.
- **Flag 2:** The quest has a second flag. Its value and discovery were not shared in the investigation notes, so this README does not claim it was found.
- **Remediation status:** The rogue host was traced to `SW-FLOOR3 Fa0/14`. Isolation and successful DHCP/DNS recovery still need confirmation in the lab.

## Lessons

- A rogue DHCP server can supply both an address configuration and an attacker-controlled DNS resolver.
- A forged DNS answer can direct a guest to a local credential-harvesting page while leaving the URL text looking familiar.
- ARP maps an IP address to a MAC address on the local network; switch MAC tables help trace that MAC to a physical switch port.
- A DHCP lease renewal does not fix the cause while an unauthorized DHCP server remains reachable.
- After containment, verify the DHCP server, DNS server, DNS answer, and browser destination from the affected client.
- In production networks, DHCP snooping and carefully assigned trusted switch ports can help block unauthorized DHCP offers.
