# Rivest Shamir Adleman

We found a paper with just this on it.

```
626 903 990 925 234 393 626 626 925 919 403 1020 1012

e = 17
n = 1067
```

## Solution

<details>

The title of the challenge is a hint. RSA encryption is named after the last names of the creators, Rivest, Shamir, Adleman. The numbers are RSA encrypted and we have part of the key.

There are a couple RSA Calculators we can use. [[1](https://www.tausquared.net/pages/ctf/rsa.html)/[2](https://www.cs.drexel.edu/~popyack/IntroCS/HW/RSAWorksheet.html)].

n is calculated by prime numbers p and q. The [factors](https://factordb.com/) of 1067 are 1, 11, 97, and 1067. So p and q are 11 and 97. Using the totient function we can get tot(n), which is 480/960. d is the modular multiplicative inverse of e, giving us 113. Now we can put in the decimal value for each letter and decrypt it, giving us number values to convert from decimal back into ASCII.

```
p = 11
q = 97
n = 1067
tot(n) = 480
e = 17
d = 113
```

Flag: ACM-RSAA-3927

</details>