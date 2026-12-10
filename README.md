# Raspberry Pi 5 Homelab: Pi-hole + WireGuard VPN

A network-wide ad and tracker blocker (Pi-hole) plus a WireGuard VPN, so I can get into my home network from anywhere and still have Pi-hole with me on the go. Both run on a Raspberry Pi 5 behind a FRITZ!Box.

> Built in September 2025, documented afterwards in December 2026.
> The order of steps and the commands come from my shell history, the dates from the timestamps of the config files.

I set up Pi-hole because I wanted to understand in practice how DNS requests and network filtering work. I added WireGuard on top because I wanted to learn how encrypted VPN tunnels, routing and port forwarding work in my own home network. Also, being able to take an ad blocker with you everywhere is just worth it!

---

## Overview

```
                       Internet
                           │
            ┌──────────────┴──────────────┐
            │   FRITZ!Box                 │  192.168.178.1
            │   DNS upstream → Pi-hole    │
            └──────────────┬──────────────┘
                           │ LAN, 1 Gbit/s
            ┌──────────────┴──────────────┐
            │   Raspberry Pi 5 (8 GB)     │  192.168.178.45 (eth0)
            │   ├─ Pi-hole v6     :53     │  → upstream: Quad9
            │   ├─ WireGuard      :51820  │  wg0: 10.7.0.1/24
            │   └─ ddclient (DynDNS)      │  → <DDNS-DOMAIN>
            └──────────────▲──────────────┘
                           │ WireGuard tunnel (UDP 51820)
                    iPhone (10.7.0.2)
```

**DNS at home:** device → FRITZ!Box → Pi-hole → Quad9

**On the go:** iPhone → WireGuard tunnel → Pi → home network / internet

---

## Hardware & Software

| Component | Details |
|---|---|
| Hardware | Raspberry Pi 5, 8 GB RAM, microSD card |
| OS | Raspberry Pi OS (Debian 12 "Bookworm"), 64-bit, desktop version |
| Router | FRITZ!Box |
| DNS filter | Pi-hole v6 |
| Upstream DNS | Quad9 (`9.9.9.9`, `149.112.112.112`) |
| Blocklist | [StevenBlack/hosts](https://github.com/StevenBlack/hosts), about 242,000 domains |
| VPN | WireGuard, set up with [Nyr/wireguard-install](https://github.com/Nyr/wireguard-install) |
| DynDNS | ddclient with FreeDNS (afraid.org) |

---

## Build log

### Background (May 2025)

The Pi had been running Raspberry Pi OS since May 2025. Up to then I only used it for Python projects and as a Linux environment.

---

### Day 1 – September 9, 2025: DynDNS and WireGuard

#### 1. Update the system

```bash
passwd
sudo apt update && sudo apt upgrade
```

#### 2. DynDNS with ddclient

My connection has a public IPv4 address, but it can change. For the VPN to be reachable from anywhere, the Pi needs a fixed name, and **ddclient** keeps that name up to date.

```bash
sudo apt install ddclient
sudo nano /etc/ddclient.conf
sudo nano /etc/default/ddclient
sudo systemctl restart ddclient
sudo systemctl status ddclient
sudo systemctl enable ddclient
```

My `/etc/ddclient.conf` (credentials and domain removed):

```ini
protocol=freedns
use=if, if=eth0
server=freedns.afraid.org
login=<LOGIN>
password=<PASSWORD>
<DDNS-DOMAIN>
```

I set up the DynDNS client directly on the Raspberry Pi because that gives me more control over the updates and logs, and I'm not stuck with the FRITZ!Box's fixed provider templates. Also, my setup stays independent of the router that way.

#### 3. WireGuard with the install script

Instead of setting up WireGuard from scratch, I used Nyr's script ([GitHub repo](https://github.com/Nyr/wireguard-install)). It installs WireGuard, creates the server and client configs, turns on IP forwarding, sets up the NAT rules as their own service (`wg-iptables.service`) and shows a QR code for the WireGuard app at the end.

```bash
wget https://git.io/wireguard -O wireguard-install.sh && sudo bash wireguard-install.sh
```

Result:

| Setting | Value |
|---|---|
| Interface | `wg0` |
| Server address in the tunnel | `10.7.0.1/24`, `fddd:2c4:2c4:2c4::1/64` |
| Port | UDP `51820` |
| Endpoint for clients | `<DDNS-DOMAIN>:51820` |
| First client | `iphone` → `10.7.0.2` |

For the clients' DNS I use the Pi-hole's tunnel IP (10.7.0.1), so all traffic gets filtered on the go too. I added the iPhone to the WireGuard app by scanning the QR code the script generated.

#### 4. Port forwarding in the FRITZ!Box

So the tunnel is reachable from outside, the FRITZ!Box has to forward the WireGuard port to the Pi:

**Internet → Freigaben → Portfreigaben** (English UI: Internet → Permit Access → Port Sharing): add the Pi as a device, new port sharing, protocol **UDP**, port **51820**.

#### 5. Troubleshooting: routing and NAT

After that it didn't work right away, so I started troubleshooting.

During this phase I also turned on SSH, so I don't have to sit right at the Pi anymore:

```bash
sudo systemctl enable --now ssh
sudo systemctl status ssh
sudo raspi-config
```

Checking network and routing:

```bash
ping -c 20 8.8.8.8
ping -c 10 192.168.178.1
ip route | grep default
sysctl net.ipv4.ip_forward
sudo wg show
```

Turning on IP forwarding permanently and setting up NAT:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
echo "net.ipv4.ip_forward=1" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p

sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
sudo apt-get install iptables-persistent -y
sudo netfilter-persistent save
sudo reboot
```

I also turned off Wi-Fi so the traffic clearly goes through `eth0`:

```bash
sudo rfkill block wifi
```

> **Looking back:** Nyr's script already sets up IP forwarding and NAT by itself, so my manual rules were probably redundant. You can still see it in the NAT table today: my MASQUERADE rule is in there twice, next to the script's own SNAT rules.

#### 6. Second client and DynDNS test

Ran the script again to add another client (laptop) and checked that the name resolves:

```bash
sudo bash wireguard-install.sh
ping -c 4 <DDNS-DOMAIN>
```

---

### Day 2 – September 10, 2025: Pi-hole

#### 1. Installation

```bash
sudo su
apt update
curl -sSL https://install.pi-hole.net | bash
pihole setpassword
```

Settings in the installer or afterwards:

| Setting | Value | Meaning |
|---|---|---|
| Interface | `eth0` | Pi-hole is connected through the LAN cable |
| Listening mode | `LOCAL` | Only answers devices from directly connected networks (LAN and VPN) |
| Upstream | Quad9 | Privacy-friendly, filters known malicious domains |
| DHCP | off | DHCP stays with the FRITZ!Box |
| DNSSEC | off | Quad9 already validates DNSSEC itself |
| Blocklist | StevenBlack/hosts | about 242,000 domains |

The web interface is at `http://192.168.178.45/admin`.

#### 2. Pointing the FRITZ!Box at Pi-hole

In the FRITZ!Box I set the Pi as the upstream DNS, so every device in the network gets filtered automatically without me having to change anything on the devices themselves.

**Internet → Zugangsdaten → DNS-Server** (English UI: Internet → Account Information → DNS Server):
- Preferred DNSv4 server: `192.168.178.45` (Pi-hole)
- Alternative DNSv4 server: `8.8.8.8` (fallback in case the Pi goes down)

I deliberately set Pi-hole as the upstream DNS in the FRITZ!Box instead of handing it out via DHCP as the local DNS server, because that way I get an automatic fallback (8.8.8.8) for the whole network right away if the Pi is ever switched off or crashes. I also didn't want every device to have to wait for its DHCP lease to run out before the change kicks in.

---

## Tests

**Is Pi-hole blocking?** Ask the Pi directly for a known ad domain:

```
$ nslookup doubleclick.net 192.168.178.45
Server:         192.168.178.45
Name:   doubleclick.net
Address: 0.0.0.0
Name:   doubleclick.net
Address: ::
```

The answer `0.0.0.0` or `::` means: blocked.

**Does it work for the whole network?** Same query through the FRITZ!Box:

```
$ nslookup doubleclick.net
Server:         192.168.178.1
*** Can't find doubleclick.net: No answer
```

The FRITZ!Box forwards the query to Pi-hole and doesn't pass the blocked answer on to the device. Result: the domain can't be reached.

**VPN:** Tested from my iPhone on mobile data with Wi-Fi off. The tunnel came up and I had access to my home network from outside.

---

## As of December 2026

| | |
|---|---|
| DNS queries (24 h) | about 540 |
| Clients visible in Pi-hole | 2 (all queries come in through the FRITZ!Box) |
| Domains on the blocklist | about 242,000 |
| WireGuard clients | 1 (`iphone`) |

---

## Lessons learned

The main thing I took away from this project is how important it is to work cleanly from the start. Install scripts like the one from Nyr take a huge amount of work off your hands, but you should still understand exactly what they configure in the background before you start fixing things by hand. Otherwise mistakes creep in fast, for example iptables rules getting appended twice with `-A` instead of checking them properly. I also learned to document while I'm setting things up (that's exactly how this repository came about) and to save credentials in a password manager right away.

---

## Sources

- [Pi-hole documentation](https://docs.pi-hole.net/)
- [Nyr/wireguard-install](https://github.com/Nyr/wireguard-install)
- [WireGuard](https://www.wireguard.com/)
- [StevenBlack/hosts](https://github.com/StevenBlack/hosts)
- [Quad9](https://quad9.net/)
- [ddclient](https://ddclient.net/)
