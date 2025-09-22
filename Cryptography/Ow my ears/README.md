# Ow my ears

We bugged a criminals phone because we knew they were sending instructions to a grunt. However, we have no idea what they said.

Note: This does not use the flag format.

## Solution

<details>

Listening to the audio, you can tell that these are phone dial tones. After some research you should find out that these tones are called DTMF tones. Using a [DTMF Decoder](https://dtmf.netlify.app/) you can decode this into numbers.

```
0001s 4........................
0002s ..44.2.88.3..............
0003s ............88.4.44.7....
0004s ......................77.
0005s 6.88.6.33.

Decoded: 44283844776863
```

Treating the gaps as spaces gives us
> 4 4283 8447 76863

There were multiple ways to communicate via phone digit pads, such as MultiTap or T9. This is T9. There are a few different T9 transcoders online, such as [dCode](https://www.dcode.fr/t9-cipher).

Flag: I hate this sound

</details>