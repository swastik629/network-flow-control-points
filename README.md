# Network Flow & Control Points

A beginner networking lab to understand how communication flows between a client and server and where traffic can be controlled, monitored, or interrupted.

## Objective

Understand how communication flows between client and server and identify key control points in network communication.

## Tools Used

* nslookup
* ping
* traceroute
* ss

## Steps Performed

1. Resolved domain names using `nslookup`
2. Tested connectivity using `ping`
3. Traced the packet path using `traceroute`
4. Observed active connections using `ss`
5. Studied HTTPS communication over port 443

## Observations

* DNS resolves domain names into IP addresses
* Traffic can pass through multiple routers before reaching the destination
* Communication depends on multiple network layers
* Routers and firewalls can act as important control points
* Different control points can allow, block, route, or monitor traffic

## Key Learnings

* User → DNS → IP → Router → Internet → Server → Response
* Communication can be controlled or blocked at multiple points
* HTTPS commonly uses TCP port 443
* Understanding the traffic path helps in troubleshooting and security analysis

## Conclusion

This project helped me build a deeper understanding of how systems communicate and where communication can be controlled, monitored, or interrupted.
