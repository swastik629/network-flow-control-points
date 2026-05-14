# Network Flow & Control Points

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
3. Traced packet path using `traceroute`
4. Observed active connections using `ss`
5. Studied HTTPS communication over port 443

## Observations

* DNS resolves domain names into IP addresses
* Data passes through multiple routers before reaching destination
* Communication depends on multiple network layers
* Firewalls and routers act as control points

## Key Learnings

* User → DNS → IP → Router → Internet → Server → Response
* Communication can be filtered or blocked at multiple layers
* HTTPS communication uses port 443

## Conclusion

This project helped build a deeper understanding of how systems communicate and where communication can be controlled, monitored, or interrupted.
