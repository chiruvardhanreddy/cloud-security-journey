# Day 6: Wireshark lab

## What I captured
- DNS: I ran nslookup example.com 8.8.8.8 and found the query and the response. The response answer showed the IP for example.com. DNS uses UDP, source port 53.
- HTTP: I ran curl.exe http://example.com. I found GET / HTTP/1.1 and HTTP/1.1 200 OK. Follow TCP Stream showed the whole request and page in plain text.
- TCP handshake: the filter tcp.flags.syn==1 showed [SYN] and [SYN, ACK]. The steps are SYN, SYN-ACK, ACK.
- HTTPS: I ran curl.exe https://example.com. The tls filter showed Client Hello, Server Hello and Application Data. The data was unreadable.

## Why it matters
- HTTP is plain text. Anyone on the network path could read a password sent over HTTP.
- HTTPS hides the content. A watcher can still see who I talked to, but not what was sent.

## Wireshark tips I learned
- The filter bar is at the top. Green means the filter is valid.
- Useful filters: dns, dns.qry.name contains "example", http, tls, tcp.flags.syn==1.
- Start the capture first, make traffic, then stop and filter.

## Windows commands
- ipconfig shows my network settings.
- Get-NetTCPConnection -State Listen lists ports Windows is waiting on, like ss -tuln on Linux.
- Event Viewer, Windows Logs, Security: 4624 is a successful logon and 4625 is a failed logon. Repeated 4625 events can mean a brute-force attack.

## Lesson
Use the curl.exe command in PowerShell, not plain curl. Capture on the connection that actually carries my traffic.
