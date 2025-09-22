# File Transfer

We've intercepted the traffic between two computers. They seemed to transfer files over the File Transfer Protocol. What password was used to log in?

## Solution

<details>

Open the PCAPNG file within the tool [Wireshark](https://www.wireshark.org/). The answer is in Packet #8 with the FTP request command PASS, and the argument ACM-FTPD-0908.

Flag: ACM-FTPD-0908

</details>