# Lookup

We know that some image was sent out from this computer, but we just can't figure out how to get to it? There aren't even HTTP requests.

## Hints

<details>
<summary>Hint #1</summary>

Use [CyberChef](https://gchq.github.io/CyberChef/#recipe=From_Base64('A-Za-z0-9%2B/%3D',true,false)) to convert the data from Base64 into a GIF image.

</details>

<details>
<summary>Hint #2</summary>

Use TShark (Command Line Wireshark) to extract the list of names.

</details>

## Solution

<details>

Open the PCAPNG file within the tool [Wireshark](https://www.wireshark.org/). You'll see 1142 DNS queries, all with differing subdomains. This is in Base64, which you'll just have to be able to somewhat recognize. While theoretically you could extract all of the domain names and add them together to then decode, it would be a massive pain. You can use a tool called TShark, which is the command line version of Wireshark. There are multiple ways to use TShark to do this.

> $ tshark -r Lookup.pcapng -Y "dns.flags.response == 0" -T fields -e dns.qry.name

Running this command gets you all of the domains queried in a list. You can copy paste this into a text editor and use find/replace to remove the extra data, and put the Base64 into [CyberChef](https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'.example.com'%7D,'',true,false,true,false)From_Base64('A-Za-z0-9%2B/%3D',true,false)Render_Image('Raw')) to decode it into an image. Or you can chain some more commands together. For example.

> $ tshark -r Lookup.pcapng -Y "dns.flags.response == 0" -T fields -e dns.qry.name | sed 's/.example.com//g' | tr -d '\n' | base64 -d > Flag.gif

Flag: ACM-EXFL-9348

</details>