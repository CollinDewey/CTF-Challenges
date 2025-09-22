# Download

We captured traffic of a user who seemingly downloaded some important data from a server. Find the data.

## Solution

<details>

Open the PCAPNG file within the tool [Wireshark](https://www.wireshark.org/).

The flag is in the form of a flag.jpg being downloaded from a web server. This can be seen in the TCP Stream #30. Use the filter `tcp.stream eq 30` to see the request and packets. You can right click a packet, hit `Follow -> HTTP/TCP Stream`. This can be reconstructed from the packets, or by using `File -> Export Objects -> HTTP`, where all downloaded items can easily be viewed. Preview flag.jpg.

Flag: ACM-HTTP-0924

</details>