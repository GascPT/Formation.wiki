
# Network scanning with NMAP

***
This technique is use to obtain information about services and hosts operate in a network.

## <u>How Port Scanning works</u>

A probe is sent to a host and the scanner will check the type of response to conclude if certain services is running on that port.<br>
These are the types of responses:<br>
        - Open, accept<br>
        - Closed, not listening<br>
        - Filtered, Dropped, Blocked<br>

## <u>Port Scanning Techniques</u>

There is differente techniques to probe a port:

- Ping: ICMP Request is sent and we are looking for any ICMP Replies.
- TCP Half Open or SYN Scan: It's a fast and sneaky scan
- TCP Connect: This port scanning technique is basically the same as the TCP Half-Open scan, but instead of leaving the target hanging, the port scanner completes the TCP connection
- UDP: UDP scans are slower than TCP scans, but there are plenty of exploitable UDP services that attackers can use.
- Stealth Scanning: The X-MAS scan sends a packet with the FIN, URG, and PUSH flags and expects an RST or no response, just like the FIN scan.


## <u>How to Detect a Port Scan?</u>

Is possible to detect a scan, using tools like an IDS or netcat.


## <u>Things I want to know more about</u>
Is it possible to use port scanning tools in large networks ?