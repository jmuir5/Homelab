# Homelab: Segmented Network with Centralised Security Monitoring

My segmented home network built on OPNsense and Proxmox, with Wazuh providing centralised logging, vulnerability detection and CIS hardening checks across 10 hosts. Built to run self-hosted services both locally and exposed to the internet, and to practise network segmentation, detection engineering and systems administration in a realistic environment.

## Goals

- Isolate internet-facing services from internal systems
- Get visibility into authentication, firewall and service activity
- Practise a repeatable patch and hardening cycle

## Architecture

![Network diagram](docs/img/network-diagram.png)

| Component                 | Role                               | Notes                                   |
|---------------------------|------------------------------------|-----------------------------------------|
| OPNsense (OptiPlex Micro) | Firewall/router, router-on-a-stick | Per-VLAN rules, WireGuard remote access |
| TL-SG108E                 | VLAN-capable switch                | 802.1Q tagging                          |
| Proxmox                   | Hypervisor                         | VMs and LXC containers                  |
| Wazuh                     | SIEM/XDR                           | 10 agents, central manager              |
| Nginx Proxy Manager       | Reverse proxy for exposed services | DMZ                                     |
| Pi-hole                   | DNS filtering                      |                                         |

## Network design

| Vlan Name  | ID | IP Range    | Purpose                                                                                                                        | Trust level/traffic policy                                                                                                                                                                            |
|------------|----|-------------|--------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| MANAGEMENT | 01 | 10.0.1.0/24 | Infrastructure services                                                                                                        | No access to other VLANs except Wazuh agent traffic to manager                                                                                                                                        |
| SERVERS    | 02 | 10.0.2.0/24 | host for services only accessible within the network or on wireguard                                                           | Limited access to shared network storage on specific ports                                                                                                                                            |
| DMZ        | 03 | 10.0.3.0/24 | hosts services that are accessible from the internet                                                                           | No access to other VLANs except for Wazuh agent traffic to the manager. Inbound traffic from the internet is via reverse proxy only, outbound traffic is limited to 80/443 and specific service ports |
| TRUSTED    | 04 | 10.0.4.0/24 | VLAN for 1 administration host                                                                                                 | Management host specifically has full access to other VLANs                                                                                                                                           |
| GUESTS     | 05 | 10.0.5.0/24 | VLAN for all other devices, including guest devices connected by wifi and  my own devices that are not the administration host | Limited access to internal servers through specific ports only including Wazuh agent traffic to the manager                                                                                           |
| WIREGUARD  | 06 | 10.0.6.0/24 | remote access                                                                                                                  | Has greater access to servers than guest, but less than the management host.                                                                                                                          |

## Security monitoring (Wazuh)

Wazuh has the following 10 hosts enrolled: 

| host                          | VLAN       | groups             |
|-------------------------------|------------|--------------------|
| OPNsense                      | MANAGEMENT | opnsense           |
| Pi-Hole LXC                   | MANAGEMENT | linux, pihole      |
| DMZ Host                      | DMZ        | linux, dmz, docker |
| PROXMOX                       | MANAGEMENT | linux, proxmox     |
| INTERNAL VM 1                 | SERVERS    | linux, docker      |
| INTERNAL VM 2                 | SERVERS    | linux, docker      |
| Mac desktop (management host) | TRUSTED    | macos              |
| Windows Desktop               | GUESTS     | windows            |
| Windows Laptop                | GUESTS     | windows            |
| Linux Laptop                  | GUESTS     | linux              |

Wazuh ingests logs from the following sources:

- **OPNsense:** audit, filter, firewall, wireguard, configd, lighttpd, kea-dhcp4 
- **Pi-Hole:** pihole.log
- **Proxmox:** auth logs
- **Docker:**  docker listener module
- **Nginx Proxy Manager:** access logs, error logs (raw, decoder planned)

## Write-ups

| Date    | Topic                             | Summary                                        |
|---------|-----------------------------------|------------------------------------------------|
| planned | Vulnerability triage and patching | *8,000+ findings → remediation process → result* |
| planned | CIS hardening of the DMZ host     | *baseline score → controls applied → result* |
| planned | Detection engineering             | *nmap and vulnerability scanning detection.*   |
| planned | Backup System | *identifying what needs to be backed up → implementing a plan to follow 3,2,1* |
## Lessons learned

I started with a flat network, with 100% of my services exposed to the internet, all on the one host, predominantly accessible through Nginx proxy manager. This was functional when I was first starting out with self hosting, but as I learnt more about cybersecurity and as I invested more into my setup, I began to understand how insecure my setup was, and how a single compromised device would expose every device on my network. 

In addition to this, I wanted to put what I had learnt to use in a practical manner, so the concepts I learnt about during my master’s degree could be put into action, rather than remaining theory, and giving me an opportunity to develop professional skills I couldn't work on in my current role.

Some of my biggest takeaways from this projects were:

- **the actual mechanics behind how VLANs work:** I understood VLANs could be enforced through separate ports, but did not understand how traffic from multiple VLANs could be communicated through a single port without compromising separation. This project taught me about 802.1Q VLAN traffic tagging, where individual packets carry a tag that is used to delineate the VLAN they belong to. 
- **Implementation of firewall rules:** one of my master’s classes touched briefly on firewall rule implementation but it was very brief. This project gave me a much more complete experience of implementing rules including an understanding of rule ordering, as well as subtle differences between similar rulesets. 
- **Wazuh setup and usage:** I had previously attempted to set up Wazuh and while I managed to enrol some agents, I didn't understand how to use the toolkit provided and didn't practice adequate isolation when setting it up in the first place (Wazuh was installed on the same host as every other service). This project gave me an opportunity to iterate on my previous attempt, and importantly a real chance to learn how to use the tools Wazuh provides, including vulnerability scanning, and CIS hardening  
- **Using AI as a tool.** I'd been sceptical of AI assistance, so I used this project to evaluate it properly. It was most useful for planning, research and fast troubleshooting. For example, it helped me identify that a USB-to-Ethernet adapter's chipset was incompatible with OPNsense, which led me to switch to a router-on-a-stick design. I verified its suggestions against documentation and my own testing, and I found it needed that scrutiny: it's a good accelerator, not a substitute for understanding the system. I plan to keep using it this way for planning and troubleshooting.

This experience has led me to soften my previous position on AI, and while I believe one must be critical of AI and its output and prevent overreliance on it, I am open to seeing what other areas I can implement in order to augment and improve my own output and learning. 

My homelab is far from complete, as demonstrated by my road map below. I am looking forward to working through each issue to create the best system I can, and to documenting my process as I go. 

## Roadmap

- [ ] **Detection engineering**
  - [ ] Custom decoder and rules for reverse proxy logs
  - [ ] Rules for detecting cross-VLAN traffic originating in the DMZ
  - [ ] Simulated attack exercises mapped to MITRE ATT&CK
  - [ ] Alert notifications
- [ ] **Access and hardening**
  - [x] ~~SSO and MFA in front of exposed services~~ not suitable for my set up in its current state
  - [x] Rate limiting and automated banning (CrowdSec or fail2ban)
  - [ ] Container hardening: per-app networks, non-root, dropped capabilities
  - [ ] Host baseline: key-only SSH, default-deny host firewalls, automated updates
  - [ ] Secrets management
  - [ ] Network hardening: tighten inter-VLAN rules and remove unneeded services
- [ ] **Resilience**
  - [ ] Backups of data and configs, with an encrypted offsite copy and tested restores
- [ ] **Documentation**
  - [ ] Publish write-ups on vulnerability triage and CIS hardening

## Repository layout

```
docs/          write-ups and diagrams
<!--configs/       sanitised config snippets
detections/    custom Wazuh decoders and rules-->
```

## Notes on sanitisation

Addresses, domains and identifiers are replaced with examples. No credentials or keys are published.