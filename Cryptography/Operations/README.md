# Exclusive or Not?
We found crumpled up homework on the ground, it came with F written in the corner. Guess somebody got a bad grade. 10101011 10010111 10011010 11011111 10010100 10011010 10000110 11011111 10001000 10010110 10010011 10010011 11011111 10010011 10011010 10011110 10011011 11011111 10001011 10010111 10011010 11011111 10001000 10011110 10000110 11010001 11011111 10111110 10111100 10110010 11010010 10110001 10110000 10101011 10111101 11010010 11000110 11001011 11001000 11001101

<details>
<summary>Solution</summary>

This text has had the NOT operation performed on it. 0 becomes 1 and 1 becomes 0. Then convert it from Binary.

[CyberChef](https://gchq.github.io/CyberChef/#recipe=From_Binary('Space',8)NOT()&input=MTAxMDEwMTEgMTAwMTAxMTEgMTAwMTEwMTAgMTEwMTExMTEgMTAwMTAxMDAgMTAwMTEwMTAgMTAwMDAxMTAgMTEwMTExMTEgMTAwMDEwMDAgMTAwMTAxMTAgMTAwMTAwMTEgMTAwMTAwMTEgMTEwMTExMTEgMTAwMTAwMTEgMTAwMTEwMTAgMTAwMTExMTAgMTAwMTEwMTEgMTEwMTExMTEgMTAwMDEwMTEgMTAwMTAxMTEgMTAwMTEwMTAgMTEwMTExMTEgMTAwMDEwMDAgMTAwMTExMTAgMTAwMDAxMTAgMTEwMTAwMDEgMTEwMTExMTEgMTAxMTExMTAgMTAxMTExMDAgMTAxMTAwMTAgMTEwMTAwMTAgMTAxMTAwMDEgMTAxMTAwMDAgMTAxMDEwMTEgMTAxMTExMDEgMTEwMTAwMTAgMTEwMDAxMTAgMTEwMDEwMTEgMTEwMDEwMDAgMTEwMDExMDE) or [CyberChef](https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'0'%7D,'2',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'1'%7D,'0',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'2'%7D,'1',true,false,true,false)From_Binary('Space',8)&input=MTAxMDEwMTEgMTAwMTAxMTEgMTAwMTEwMTAgMTEwMTExMTEgMTAwMTAxMDAgMTAwMTEwMTAgMTAwMDAxMTAgMTEwMTExMTEgMTAwMDEwMDAgMTAwMTAxMTAgMTAwMTAwMTEgMTAwMTAwMTEgMTEwMTExMTEgMTAwMTAwMTEgMTAwMTEwMTAgMTAwMTExMTAgMTAwMTEwMTEgMTEwMTExMTEgMTAwMDEwMTEgMTAwMTAxMTEgMTAwMTEwMTAgMTEwMTExMTEgMTAwMDEwMDAgMTAwMTExMTAgMTAwMDAxMTAgMTEwMTAwMDEgMTEwMTExMTEgMTAxMTExMTAgMTAxMTExMDAgMTAxMTAwMTAgMTEwMTAwMTAgMTAxMTAwMDEgMTAxMTAwMDAgMTAxMDEwMTEgMTAxMTExMDEgMTEwMTAwMTAgMTEwMDAxMTAgMTEwMDEwMTEgMTEwMDEwMDAgMTEwMDExMDE)

The key will lead the way. ACM-XORD-3234

Flag: ACM-XORD-3234

</details>


# Exclusive or Not? 2

We found another paper. Very similar to the first, it also came with F written in the corner. These students must be really lost.

> [gj/djv/xfcc/cjnk/{gj/xnv!/NLB"W@]K"<=<;

<details>
<summary>Solution</summary>

This text has been XOR-ed with the key 0x07.

[CyberChef](https://gchq.github.io/CyberChef/#recipe=XOR(%7B'option':'Hex','string':'F'%7D,'Standard',false)&input=W2dqL2Rqdi94ZmNjL2Nqbmsve2dqL3hudiEvTkxCIldAXUsiPD08Ow)

The key will lead the way. ACM-XORD-3234

Flag: ACM-XORD-3234

</details>

# Dots and Dashes

```
..-. .-. --- --
- .... .. ...
.-.. .- -. -..
- .... .- -
.-- .
.-. . ... .. -.. . --..--
- .... . .-. .
. -..- .. ... - ...
--- -. .
..-. .-.. .- --.
- .... .- -
... - .- -. -.. ...
.- -... --- ...- .
- .... . --
.- .-.. .-.. .-.-.-
- .... .- -
..-. .-.. .- --.
.. ...
-.- -. --- .-- -.
.- ...
.- -.-. -- -....- -- .-. ... . -....- ..--- ...-- --... --...
```

<details>
<summary>Solution</summary>

This is morse code.

[CyberChef](https://gchq.github.io/CyberChef/#recipe=From_Morse_Code('Space','Line%20feed')&input=Li4tLiAuLS4gLS0tIC0tCi0gLi4uLiAuLiAuLi4KLi0uLiAuLSAtLiAtLi4KLSAuLi4uIC4tIC0KLi0tIC4KLi0uIC4gLi4uIC4uIC0uLiAuIC0tLi4tLQotIC4uLi4gLiAuLS4gLgouIC0uLi0gLi4gLi4uIC0gLi4uCi0tLSAtLiAuCi4uLS4gLi0uLiAuLSAtLS4KLSAuLi4uIC4tIC0KLi4uIC0gLi0gLS4gLS4uIC4uLgouLSAtLi4uIC0tLSAuLi4tIC4KLSAuLi4uIC4gLS0KLi0gLi0uLiAuLS4uIC4tLi0uLQotIC4uLi4gLi0gLQouLi0uIC4tLi4gLi0gLS0uCi4uIC4uLgotLi0gLS4gLS0tIC4tLSAtLgouLSAuLi4KLi0gLS4tLiAtLSAtLi4uLi0gLS0gLi0uIC4uLiAuIC0uLi4uLSAuLi0tLSAuLi4tLSAtLS4uLiAtLS4uLg)

FROM THIS LAND THAT WE RESIDE, THERE EXISTS ONE FLAG THAT STANDS ABOVE THEM ALL. THAT FLAG IS KNOWN AS ACM-MRSE-2377

Flag: ACM-MRSE-2377

</details>