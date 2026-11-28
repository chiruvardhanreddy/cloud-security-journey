# Day 4: Networking basics

## Words I learned
- IP address: the address of a device.
- Subnet: a group of IP addresses.
- CIDR: the size of the group. Addresses = 2 to the power of (32 minus the number).
- DNS: turns names like github.com into IP addresses.
- Port: a numbered door for a service (80 web, 443 HTTPS, 22 SSH, 53 DNS).
- Private ranges: 10.x.x.x, 172.16 to 172.31, 192.168.x.x. Public IPs work on the internet.

## Commands
- ip a: shows my IP and CIDR. Mine is a private /20 network.
- ping -c 4 google.com: sends 4 test messages. Replies mean the internet and DNS work.
- nslookup and dig: ask DNS for an IP. The first Address line in nslookup is the DNS server, not the website.
- curl -I https://example.com: shows response headers and the status code.
- ss -tuln: lists listening ports. An unexpected open port is a security finding.

## Status codes
- 200 OK, 301 moved, 403 forbidden, 404 not found.
- https://example.com/doesnotexist returned 404.

## CIDR practice
- /30 = 4 addresses
- /20 = 4,096 addresses
- /24 = 256 addresses, /16 = 65,536 addresses
- AWS reserves 5 addresses in every subnet.

## Lesson
I mixed up the DNS server address with the website address. The website IP is on the line after "Name:".
