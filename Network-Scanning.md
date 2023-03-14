# Network Scan with NMAP
[port scanner reading](https://www.varonis.com/blog/port-scanning-techniques)

- Port scanners are computer programs that checks to see if a computers network ports are in one of three states. open, filtered, or closed.
- port scanners send network requests to a TCP or UDP port and the ports response will indicate what status it is in.
- three responses when port scanners request to connect.
1. open, accepted - theres a response and the computer asks if you need it to do something.
2. closed, not listening - computer will respond with a prompt stating that the port is unavailable.
3. filtered, dropped, blocked - no response
- the TCP transaction protocol is trpically more structured. there will be error checks, verifications and three-way handshakes to ensure data packets are sent in order
- UDP doesn't have the extra features that TCP does, but is usually faster. it is connectionless so all it does is send packets.