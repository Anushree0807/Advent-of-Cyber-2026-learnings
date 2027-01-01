# Day 20: Casing the Joint (Nmap)

## Core idea

Port scanning finds which doors on a target are open and what service is behind each one.  
Open = something answers. Filtered = a firewall blocks the probe.  

## Tool

Nmap (Network Mapper), plus nc (netcat) for banner grabbing.

## Table

| Port      | State    | Service      | Note                                   |
|-----------|----------|--------------|----------------------------------------|
| 22/tcp    | open     | ssh          |                                        |
| 80/tcp    | open     | http         | Dashboard; hint in page source         |
| 1225/tcp  | filtered | slinkysearch | Gated by firewall, opened by knocking  |
| 3000/tcp  | open     | ppp          | Talks first: banner grab with nc       |
| 8080/tcp  | open     | http-proxy   | Version scan: GridManager 1.6.1        |
| 40311/udp | open     | unknown      | Found via hint; UDP scan needed        |

## What I did

1. `nmap <IP>`: default scan, top 1000 TCP ports. Found 4 open.
2. `nmap -p- <IP>`: all 65535 TCP ports. Found 1225 filtered.
3. `curl http://<IP>`: read the page source. Hint: relay on UDP 40311.
4. `nmap -sV -p 8080 <IP>`: version detection. Got GridManager 1.6.1.
5. `nc <IP> 3000`: banner grab. Service sent its greeting on connect.
6. `sudo nmap -sUVC -p 40311 <IP>`: UDP scan. Raw UDP needs root.
7. Sent the three-port knock sequence from the UDP reply, in order. Port 1225 opened for my IP.

## Fix (defender view)

- Close or firewall unused ports (3000, 8080, 40311).
- Patch GridManager 1.6.1 or upgrade it.
- Remove hints and comments from public web pages.
- Don't let services send details on connect.

## Takeaway

Scan wide, then deep: default, then -p-, then -sV on what's open.  
Filtered ports still exist; they are not safe.  
UDP needs sudo and gives weaker answers than TCP.
