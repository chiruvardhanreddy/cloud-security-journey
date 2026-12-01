# Day 5: TCP, UDP, HTTP, TLS and firewalls

## TCP vs UDP
| | TCP | UDP |
|---|---|---|
| Delivery | Guaranteed, ordered | No guarantee |
| Speed | Slower | Faster |
| Examples | Web, SSH | DNS, video |

## HTTP vs HTTPS
| | HTTP | HTTPS |
|---|---|---|
| Encrypted | No | Yes (TLS) |
| Port | 80 | 443 |
| Risk | Readable by anyone on the path | Protected, but check the certificate |

## What I learned
- TLS encrypts HTTP traffic. A certificate shows who the site is (subject) and who vouches for it (issuer), plus valid dates.
- curl -v shows each step: TCP connection, TLS handshake, then the HTTP status.
- curl -I shows only the headers and the status code.
- openssl s_client lets me inspect a certificate and the TLS version.
- A firewall allows or blocks traffic by port, source and direction. In AWS this will be a security group.
- NAT lets many private devices share one public IP.
- ufw status was inactive in WSL, which is normal.

## Mini challenge
- GitHub TLS version: 1.3
- GitHub certificate issuer: Oct 30 00:00:00 2026 GMT
- GitHub certificate expires: Jan 27 23:59:59 2027 GMT
- SSH uses TCP on port 22.
- A login page must use HTTPS so passwords cannot be stole because https gives the encryption
