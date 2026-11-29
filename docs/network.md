# Network

Summarizes the network topology, IP addresses, roles and caveats of the local networ

| Host | IP | Current Role |
|---|---|---|
| router | 192.168.0.1 | gateway |
| switch | 192.168.0.35 | managed L2 switch, PoE |
| melchior-1 | 192.168.0.146*  | original 'lab' server |
| balthasar-2 | 192.168.0.10 | Proxmox, on demand |
| casper-3 | TBD | for later pve clustering, kubernetes (Asus Flip*) |
| NERV | TBD | QDevice + WoL (substitute quorum vote while casper-3 isn't setup yet and before a fully fledged *cluster* is established)

\* DHCP-assigned and made static, will adjust to maintain convention

## Standard DNS config

Currently set in place for **balthasar-2**

| DNS Server | IP | Role
|---|---|---|
| Router (to ISP's DNS) | 192.168.0.1 | Primary |
| Cloudflare's Public DNS | 1.1.1.1 | Backup 1 |
| Google's Public DNS | 8.8.8.8 | Backup 2 |
