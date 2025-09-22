# Download

An attacker was sending data to their own servers, but we can't figure out what they sent.

## Solution

<details>

Open the PCAPNG file within the tool [Wireshark](https://www.wireshark.org/). From here you can see a bunch of ICMP Ping queries and DNS requests. There is nothing interesting about the DNS requests, but the ping requests have extra data. Click on the packet, and on the packet analysis area, view the bytes used for Data within the Internet Control Message Protocol section. Each request has a reply with the same bytes. Go through all of the ICMP requests and add up the data to form the hidden message, which is

> The flag is 'ACM-PING-3153'. Isn't that pretty cool?

Flag: ACM-PING-3153

</details>