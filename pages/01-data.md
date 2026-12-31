---
title: "01 - Data"
prev: null
next: "02-data"
---

# 01 - Data (1/2)

At the core, a computer is a glorified calculator. It manipulates numbers. This
means that whether we browse videos online, listen for music, or play a
multiplayer game, all we see is built off numbers.

Building a robust understanding of this simple idea will be useful as we explore
and "rebuild" C++ from its most elementary pieces.

```principle
Excellence in (pretty much) any domain is better demonstrated by a deep mastery
of its basics, rather than a catalogue of its most obscure subtleties. 
```
### Binary

If you can read in English, chances are you are familiar with numbers expressed
in base ten (decimal). In this numeration system, there are 10 different digits
(0..9), and, for instance, a 3-digit number can express 1000 different values:
from 0 to 999.

The computer internally uses a different numeration system, where there are only
two different digits (0, 1). We can call it "base two", or binary.

In the same way that in base ten, `10` really means "one more than our highest
digit 9"; in base two, `10` means "one more than our highest digit 1", and thus
represents the number two.

In binary, a 3-digit number can only express 8 different values: 0, 1, 10 (two),
11 (three), 100 (four), 101 (five), 110 (six), and 111 (seven). It makes the
numbers very long, but apart from this it doesn't change much.

A digit in binary is called a **bit**.

> There are 10 types of people: those who understand binary and those who don't.

```aside: Note
We won't go into details over the binary representation of numbers for now as
it is not required for our current purpose. If you wish to investigate the
subject, there are many good resources online.
- [Khan Academy](https://www.khanacademy.org/computing/computers-and-internet/xcae6f4a7ff015e7d:digital-information/xcae6f4a7ff015e7d:binary-numbers/a/bits-and-binary)
- [Practical Networking YouTube](https://www.youtube.com/watch?v=RrJXLdv1i74)
```

### Octet

An Octet is nothing more than a binary number made of 8 binary digits (8 bits).
It can express 256 different values: from 0 to 11111111 in binary, which in
decimal is 255.

If you are bothered by the binary, it is fine to just admit an octet is a
number that can have one of the 256 values between 0 and 255 (included).

```illus: Example
In this chapter we will use the number `163` for our examples.

Since it is within the [0..255] range, it can be represented as an Octet. In
binary it is written as: `10100011`.

<svg width="100%" style="max-width:300px;display: block;margin: auto;" viewBox="150 75 194 122">
  <rect x="34.2" y="16.993" width="433.177" height="235.373" rx="6" fill="var(--bg, #0f1117)" stroke="var(--border, #2a2f3d)" stroke-width="1" style="stroke-width: 1px;"/>
  <line x1="306.445" y1="81.504" x2="306.444" y2="131.028" stroke-width="0.5" style="stroke-width: 0.5px; stroke: var(--text, #cdd4e0); transform-origin: 303.861px 106.266px 0px;"/>
  <line x1="286.874" y1="81.504" x2="286.873" y2="131.027" stroke-width="0.5" style="stroke-width: 0.5px; stroke: var(--text, #cdd4e0); transform-origin: 284.29px 106.266px 0px;"/>
  <line x1="267.302" y1="81.504" x2="267.302" y2="131.027" stroke-width="0.5" style="stroke-width: 0.5px; stroke: var(--text, #cdd4e0); transform-origin: 264.719px 106.266px 0px;"/>
  <line x1="247.731" y1="81.504" x2="247.731" y2="131.027" stroke-width="0.5" style="stroke-width: 0.5px; stroke: var(--text, #cdd4e0); transform-origin: 245.148px 106.266px 0px;"/>
  <line x1="228.16" y1="81.504" x2="228.16" y2="131.027" stroke-width="0.5" style="stroke-width: 0.5px; stroke: var(--text, #cdd4e0); transform-origin: 225.577px 106.266px 0px;"/>
  <line x1="208.589" y1="81.504" x2="208.589" y2="131.027" stroke-width="0.5" style="stroke-width: 0.5px; stroke: var(--text, #cdd4e0); transform-origin: 206.006px 106.266px 0px;"/>
  <line x1="189.018" y1="81.504" x2="189.018" y2="131.027" stroke-width="0.5" style="stroke-width: 0.5px; stroke: var(--text, #cdd4e0); transform-origin: 186.435px 106.266px 0px;"/>
  <line x1="326.019" y1="81.504" x2="326.019" y2="131.027" stroke-width="0.5" style="stroke-width: 0.5px; stroke: var(--text, #cdd4e0); transform-origin: 323.435px 106.266px 0px;"/>
  <line x1="169.018" y1="81.504" x2="169.018" y2="131.027" stroke-width="0.5" style="stroke-width: 0.5px; stroke: var(--text, #cdd4e0); transform-origin: 166.435px 106.266px 0px;"/>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 11px; text-anchor: middle; stroke-width: 1px;" x="191.873" y="149.691">+</text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 11px; text-anchor: middle; stroke-width: 1px;" x="206.873" y="149.691">+</text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 11px; text-anchor: middle; stroke-width: 1px;" x="229.873" y="149.691">+</text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 11px; text-anchor: middle; stroke-width: 1px;" x="247.873" y="149.691">+</text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 11px; text-anchor: middle; stroke-width: 1px;" x="267.873" y="149.691">+</text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 11px; text-anchor: middle; stroke-width: 1px;" x="287.873" y="149.691">+</text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 11px; text-anchor: middle; stroke-width: 1px;" x="306.873" y="149.691">+</text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle; stroke-width: 1px;" x="198.912" y="169.635"><tspan style="font-size: 11px; word-spacing: 0px; stroke-width: 1px;">160</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle; stroke-width: 1px;" x="306.912" y="169.635"><tspan style="font-size: 11px; word-spacing: 0px; stroke-width: 1px;">3</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 11px; text-anchor: middle; stroke-width: 1px;" x="253.513" y="169.691">+</text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle; stroke-width: 1px;" x="253.912" y="187.635"><tspan style="font-size: 11px; word-spacing: 0px; stroke-width: 1px;">163</tspan></text>
  <line x1="158" y1="80.53" x2="337.999" y2="80.53" stroke="var(--text, #cdd4e0)" stroke-width="1" style="stroke-width: 1px;"/>
  <line x1="158.001" y1="130.974" x2="338" y2="130.974" stroke="var(--text, #cdd4e0)" style="stroke-width: 0.5px;"/>
  <line x1="169.152" y1="154.974" x2="224.401" y2="154.974" stroke="var(--text, #cdd4e0)" style="stroke-width: 0.5px;"/>
  <line x1="294.759" y1="154.974" x2="318.836" y2="154.974" stroke="var(--text, #cdd4e0)" style="stroke-width: 0.5px;"/>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" transform="matrix(1, 0, 0, 1, -122.820297, -77.757935)"><tspan style="font-size: 16px;" x="301.732" y="175.393">1</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" y="110.635" x="178.912"><tspan style="font-size: 16px; word-spacing: 0px;" x="178.912" y="110.635"/><tspan style="word-spacing: 0px;">×</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" y="123.635" x="178.912"><tspan style="font-size: 11px; word-spacing: 0px;">128</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" x="178.912" y="149.635"><tspan style="font-size: 11px; word-spacing: 0px;">128</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" x="199.184" y="149.635"><tspan style="font-size: 11px; word-spacing: 0px;">0</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" transform="matrix(1, 0, 0, 1, -102.548256, -77.757935)"><tspan style="font-size: 16px;" x="301.732" y="175.393">0</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" x="199.184" y="123.635"><tspan style="font-size: 11px; word-spacing: 0px;">64</tspan><tspan style="font-size: 11px; word-spacing: 0px;"/></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" y="110.635" x="199.184"><tspan style="font-size: 16px; word-spacing: 0px;" x="199.184" y="110.635"/><tspan style="word-spacing: 0px;">×</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" transform="matrix(1, 0, 0, 1, -83.391724, -77.757927)"><tspan style="font-size: 16px;" x="301.732" y="175.393">1</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" y="110.635" x="218.34"><tspan style="font-size: 16px; word-spacing: 0px;" x="218.34" y="110.635"/><tspan style="word-spacing: 0px;">×</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" y="123.635" x="218.34"><tspan style="font-size: 11px; word-spacing: 0px;">32</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" x="218.34" y="149.635"><tspan style="font-size: 11px; word-spacing: 0px;">32</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" transform="matrix(1, 0, 0, 1, -63.677437, -77.757927)"><tspan style="font-size: 16px;" x="301.732" y="175.393">0</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" y="110.635" x="238.055"><tspan style="word-spacing: 0px;">×</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" x="238.055" y="123.635"><tspan style="font-size: 11px; word-spacing: 0px;">16</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" x="238.055" y="149.635"><tspan style="font-size: 11px; word-spacing: 0px;">0</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" x="257.769" y="149.635"><tspan style="font-size: 11px; word-spacing: 0px;">0</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" x="257.769" y="123.635"><tspan style="font-size: 11px; word-spacing: 0px;">8</tspan><tspan style="font-size: 11px; word-spacing: 0px;"/></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" x="257.769" y="110.635"><tspan style="word-spacing: 0px;">×</tspan><tspan style="font-size: 11px; word-spacing: 0px;"/><tspan style="font-size: 11px; word-spacing: 0px;"/></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" transform="matrix(1, 0, 0, 1, -43.963165, -77.757927)"><tspan style="font-size: 16px;" x="301.732" y="175.393">0</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" x="277.483" y="149.635"><tspan style="font-size: 11px; word-spacing: 0px;">0</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" x="277.483" y="123.635"><tspan style="font-size: 11px; word-spacing: 0px;">4</tspan><tspan style="font-size: 11px; word-spacing: 0px;"/></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" x="277.483" y="110.635"><tspan style="word-spacing: 0px;">×</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" transform="matrix(1, 0, 0, 1, -24.248856, -77.757927)"><tspan style="font-size: 16px;" x="301.732" y="175.393">0</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" transform="matrix(1, 0, 0, 1, -4.53457, -77.757927)"><tspan style="font-size: 16px;" x="301.732" y="175.393">1</tspan><tspan/><tspan style="font-size: 11px;"/><tspan style="font-size: 11px;"/></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" y="110.635" x="297.197"><tspan style="word-spacing: 0px;">×</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" y="123.635" x="297.197"><tspan style="font-size: 11px; word-spacing: 0px;">2</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" x="297.197" y="149.635"><tspan style="font-size: 11px; word-spacing: 0px;">2</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" transform="matrix(1, 0, 0, 1, 15.179707, -77.757935)"><tspan style="font-size: 16px;" x="301.732" y="175.393">1</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" x="316.912" y="110.635"><tspan style="font-size: 16px; word-spacing: 0px;" x="316.912" y="110.635"/><tspan style="word-spacing: 0px;">×</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" x="316.912" y="123.635"><tspan style="font-size: 11px; word-spacing: 0px;">1</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle;" x="316.912" y="149.635"><tspan style="font-size: 11px; word-spacing: 0px;">1</tspan></text>
</svg>


```

## Byte

A Byte is the smallest "addressable" unit of memory for a computation system.
We will unpack what this means later on. In practice, it is almost always the
same thing as an Octet: an 8-digit binary number.

```aside> Almost? ...
If we want to be very accurate, in C++, the only guarantee we have is that a
Byte is *at least* 8 bits long. It could be more.

The [Texas Instrument TMS320C28x](https://www.ti.com/lit/ug/spru514z/spru514z.pdf)
architecture is a good example: in this architecture, a Byte is made of 16
digits.

Nowadays, such cases are exceptions, rare and far between. We will assume
8-bits Bytes in this course, as it is the common case and adapting what will be
said to exotic larger-Byte cases should be straightforward.

If we write portable code (code that should work on any computer) we can only
rely on the "at least" guarantee and consider that on most architectures, a
Byte cannot express more than 256 distinct values.
```

The important difference for us is that an octet is an 8-digit binary number,
while a Byte is "what the computer works with". We are specifically interested
in the latter. 

So a Byte is the smallest kind of number the computer can work with. It is made
of at least 8 binary digits, and thus can express 256 distinct values.

### Bytes as characters

Since the early 80s, we have been using a standard called
[ASCII](href="https://en.wikipedia.org/wiki/ASCII") to match numbers between 0
and 255 to specific characters.

To be precise, the ASCII standard existed since 1961, but only maps numbers
between 0 and 127 to characters. The remaining mapping for numbers between 128
and 255 (included) is known as "extended ASCII", and comes in different flavours
such as Windows-1252, ISO 8859-1 (Latin-1), or CP437, so that in practice Linux
and Windows machines can sometimes disagree on less common characters.

```illus: Example
Since the number `163` is beyond `127`, it is part of the extended ASCII values,
where standards can disagree.

With Windows-1252 and ISO-8859-1 extensions, `163` maps to the character `'£'`.

On older systems (typically IBM) using the CP437 extension of ASCII, `163`
represents the character `'ú'`.
```

It is worth noting that the character `'1'` in the ASCII standard is encoded by
the number `49`. Although this number can seem arbitrary when expressed in
decimal, it makes more sense for those familiar with its binary representation
(32 + 16 + 1): numbers are encoded with a 48 prefix + the encoded number.

ASCII is a very common way of interpreting numbers as (Latin) characters, but by
no means the only one.
- IBM has its own encoding: [EBCDIC](https://en.wikipedia.org/wiki/EBCDIC).
- UTF-8 is another very common encoding, particularly in modern systems, and
  we'll get back to it in the next chapter.

### Bytes as true/false, on/off, yes/no values

Such value pairs are called Boolean values (from <a
href="https://en.wikipedia.org/wiki/George_Boole" target="_blank"
rel="noopener">George Boole</a>), and are extremely common as they represent the
simplest switch between two states, such as the dark/light theme switch in the
upper-right corner of this page, the ever-present tickbox, or a "yes/no" answer.

Although only one binary digit (0, 1) would be sufficient to encode this
information, in C++ at least a full Byte (8 bits) is used for the boolean
representation. The reasons for this will make more sense later in this series,
but for now we can say this is because a Byte is the smallest unit of memory
the system can work with.

**Through the boolean lens, numbers are interpreted in this way: if the number
is `0`, it is `false`; otherwise, it is `true`.**

```illus: Example
So our `163` is `true` if we look at it as a boolean value.
```

<p align="center">
  <img alt="Phineas meme: &quot;Isn't it a little wasteful? - Yes, yes it is&quot;"
    src="imgs/FWastefulMeme.jpg" width="100%" style="max-width:400px"/>
</p>

Now, programmers usually hate wasting. If you are curious you can expand this
box:

````aside> Can we do better? Bytes as multiple booleans...

Sometimes, we want to store several true/false values, for instance when storing
user preferences which are often a collection of yes/no answers. In this case,
we sometimes decide to look at the Byte as multiple true/false values at once.

Since a simple true/false value can be expressed using a single binary digit (0,
1), and a Byte is made of 8 binary digits, we can store the values of 8
true/false values in a single Byte.

The downside of this approach is its added complexity: it is a little more
involved and more error-prone to write and retrieve these values.

Readers who are familiar with binary representations probably understand this
immediately.

Since a Byte is a number made of 8 digits (bits) that can take one of two
values each (0 or 1), each digit can encode a true (1) or false (0) value.

You could visualise the Byte as a row of 8 switches:

<p align="center">
  <img alt="8 switches" src="imgs/8switches.webp" width="100%"/>
</p>

Each switch is one of the 8 digits, and when the switch is off, that specific
digit is 0; when that switch is on, that specific digit is 1.

```illus: Example
The number `163` in this representation would be Switch 1, 3, 7, and 8 in
position "On", and Switches 2, 4, 5, and 6 in position "Off".
<br/>
Or the sequence `true`, `false`, `true`, `false`, `false`, `false`, `true`,
`true`.

Note how this matches [the binary representation of `163`](#octet).
```

````

### Signed Bytes

A range from 0 to 255 is useful, but sometimes we also want to use negative
values. Since our Byte can only represent 256 distinct values, we will have to
repurpose some of these values to become negative.

<svg viewbox="0 0 592 50" width="100%" style="display:block;margin:auto;--rect-width:588px;--neg-width:294px;max-width:594px;">
    <rect x="2" y="2" style="width:var(--neg-width);" height="40" fill="var(--illus)" stroke="rgb(128,128,128)" stroke-width="2"/>
    <rect x="2" y="2" style="transform:translateX(var(--neg-width));width:calc(var(--rect-width) - var(--neg-width));" height="40" fill="var(--aside)" stroke="rgb(128,128,128)" stroke-width="2" />
    <text x="2" y="27" style="transform:translateX(calc(var(--neg-width) / 2));" fill="var(--text)" font-family="sans-serif" font-size="14" text-anchor="middle">[0..127]</text>
    <text x="2" y="27" style="transform:translateX(calc(3 * var(--neg-width) / 2));" fill="var(--text)" font-family="sans-serif" font-size="14" text-anchor="middle">[128..255]</text>
</svg>

<br/>We achieve this by splitting the values of the Byte in two. The first half
remains unchanged: [0..127] continue to represent the numbers from 0 to 127, but
the second half, from 128 to 255 is moved to the negative range.<br/>

<svg width="100%" style="display:block;margin:auto;--rect-width:588px;--neg-width:294px;max-width:592px;" viewBox="-100,0,592, 100">
    <rect x="2" y="2" style="transform:translateX(var(--neg-width));width:var(--neg-width);" height="40" fill="none" stroke="rgb(128,128,128)" stroke-width="2" stroke-dasharray="5,5" />
    <rect x="2" y="2" style="transform:translateX(calc(-1 * var(--neg-width)));width:var(--neg-width);" height="40" fill="none" stroke="rgb(128,128,128)" stroke-width="2" stroke-dasharray="5,5" />
    <rect x="2" y="2" style="width:var(--neg-width);" height="40" fill="var(--illus)" stroke="rgb(128,128,128)" stroke-width="2" />
    <rect x="2" y="55" style="transform:translateX(50px);width:calc(var(--rect-width) - var(--neg-width));" height="40" fill="var(--aside)" stroke="rgb(128,128,128)" stroke-width="2"/>
    <text x="2" y="27" style="transform:translateX(calc(var(--neg-width) / 2));" fill="var(--text)" font-family="sans-serif" font-size="14" text-anchor="middle">[0..127]</text>
    <text x="2" y="80" style="transform:translateX(calc(50px + var(--neg-width) / 2));" fill="var(--text)" font-family="sans-serif" font-size="14" text-anchor="middle">[128..255]</text>
    <path d="M 400,27 Q 400,80 346,80" fill="none" stroke="var(--aside-border)" stroke-width="2" />
    <path d="M -80,27 Q -80,80 55,80" fill="none" stroke="var(--aside-border)" stroke-width="2" />
    <path d="M -80 25 L -85 37 L -72 35 Z" fill="var(--aside-border)" />
</svg>

<br/>
We have to be a little careful there. In a similar way that the character `'1'`
was an interpretation of the number `49`, the negative numbers [-128..-1] are an
interpretation of the numbers in the range [128..255].
<br/><br/>

<svg viewbox="0 0 592 100" width="100%" style="display:block;margin:auto;--rect-width:588px;--neg-width:294px;max-width:592px;">
    <rect x="2" y="2" style="width:var(--neg-width);" height="40" fill="var(--aside)" stroke="rgb(128,128,128)" stroke-width="2" />
    <rect x="2" y="2" style="transform:translateX(var(--neg-width));width:calc(var(--rect-width) - var(--neg-width));" height="40" fill="var(--illus)" stroke="rgb(128,128,128)" stroke-width="2"/>
    <text x="2" y="27" style="transform:translateX(calc(var(--neg-width) / 2));" fill="var(--text)" font-family="sans-serif" font-size="14" text-anchor="middle">[-128..-1]</text>
    <text x="2" y="27" style="transform:translateX(calc(3 * var(--neg-width) / 2));" fill="var(--text)" font-family="sans-serif" font-size="14" text-anchor="middle">[0..127]</text>
    <path d="M 3 22 L 12 72" stroke="var(--text)" stroke-width="2"/>
    <text x="15" y="69" fill="var(--text)" font-family="sans-serif" font-size="14" text-anchor="start">This value is still 128,</text>
    <text x="15" y="89" fill="var(--text)" font-family="sans-serif" font-size="14" text-anchor="start">but it now represents -128</text>
    <path d="M 293 22 L 284 72" stroke="var(--text)" stroke-width="2"/>
    <text x="287" y="69" fill="var(--text)" font-family="sans-serif" font-size="14" text-anchor="start">This value is still 255,</text>
    <text x="287" y="89" fill="var(--text)" font-family="sans-serif" font-size="14" text-anchor="start">but it now represents -1</text>
</svg>

<br/>
To look at it the other way around:

<svg viewbox="0 0 592 100" width="100%" style="display:block;margin:auto;--rect-width:588px;--neg-width:294px;max-width:592px;">
    <rect x="2" y="2" style="width:var(--neg-width);" height="40" fill="var(--illus)" stroke="rgb(128,128,128)" stroke-width="2" />
    <rect x="2" y="2" style="transform:translateX(var(--neg-width));width:calc(var(--rect-width) - var(--neg-width));" height="40" fill="var(--aside)" stroke="rgb(128,128,128)" stroke-width="2" />
    <text x="2" y="27" style="transform:translateX(calc(var(--neg-width) / 2));" fill="var(--text)" font-family="sans-serif" font-size="14" text-anchor="middle">[0..127]</text>
    <text x="2" y="27" style="transform:translateX(calc(3 * var(--neg-width) / 2));" fill="var(--text)" font-family="sans-serif" font-size="14" text-anchor="middle">[-128..-1]</text>
    <path d="M 2 40 L 2 60" stroke="var(--text)" stroke-width="2"/>
    <text x="0" y="75" fill="var(--text)" font-family="sans-serif" font-size="14" text-anchor="start">0</text>
    <path d="M 294 40 L 292 60" stroke="var(--text)" stroke-width="2"/>
    <text x="292" y="75" fill="var(--text)" font-family="sans-serif" font-size="14" text-anchor="end">127</text>
    <path d="M 298 40 L 300 60" stroke="var(--text)" stroke-width="2"/>
    <text x="300" y="75" fill="var(--text)" font-family="sans-serif" font-size="14" text-anchor="start">128</text>
    <path d="M 590 40 L 590 60" stroke="var(--text)" stroke-width="2"/>
    <text x="592" y="75" fill="var(--text)" font-family="sans-serif" font-size="14" text-anchor="end">255</text>
</svg>

After 127, we start interpreting values as negative number, from -128 to -1 in
ascending order.

<br/>

```illus: Example
In this representation, our `163` is above 127, so it is interpreted as a
negative number: `-93`.
```

````pitfall: Subtlety
Notice the asymmetry between the largest `127` and the lowest `-128` values
that can be represented with a signed Byte.

This is due to having `0` between the strictly positive and strictly negative
numbers, but an even number of possible values for a Byte (256). So there are
128 strictly negative values, 1 zero, and 127 strictly positive values.

Because of this, taking the negative of a signed Byte whose value is `-128` is
an invalid operation (Undefined Behaviour), as it would yield `128` which cannot
be represented as a signed Byte. In practice, although doing this operation
could lead to a crash (Undefined Behaviour is something we should avoid as much
as possible), many compilers would return `-128` as the result for this
operation (`-(-128)` => `-128`), which is obviously mathematically incorrect,
and can be quite confusing.

```aside> Why? (Requires familiarity with binary representations) ...

In practice, to negate a signed integer, the CPU is likely to invert all the
bits and add 1.

Yes, that works. In all the valid cases, that is.

- Consider `1`. Inverting all the bits gives `11111110` in binary. And adding 1
  to this gives `11111111`, 255 in decimal, which, if you check above, happens
  to be the representation of `-1`,
- Consider `-127`, which is `10000001` in binary. If we invert it, we get
  `01111110`. Then add 1 => `01111111`, 127 in decimal.
- Consider `0`. Inverting all the bits gives `11111111` in binary. Add 1 and
  every digit carries to the next, until the carry exceeds the number of digits,
  leaving only 0s: `00000000`.

But what happens with `-128`? We apply same pattern, of course.
- `-128` is `10000000` in binary. When we invert it, we get `01111111`. To which
  we add 1, giving `10000000`, back to `-128` in decimal.
```

````

### Bytes as light intensity

Some interpretations are relatively straight-forward. The screen displays
pixels, and these pixels can send more or less light intensity. We can interpret
the value of a Byte as how bright we want a pixel to be.

```illus: Example
- At <code>&nbsp;0&nbsp;</code>, it is <span style="display: inline-block; width: 1.1em; height: 1.1em; background-color: #000000;border: 1px solid var(--text);vertical-align:middle;"></span> black.
- At `163`, it is 
<span style="display: inline-block; width: 1.1em; height: 1.1em; background-color: #A3A3A3;border: 1px solid var(--text);vertical-align:middle;"></span> a medium light-ish gray.
- At `255`, it is <span style="display: inline-block; width: 1.1em; height: 1.1em; background-color: #ffffff;border: 1px solid var(--text);vertical-align:middle;"></span> white.
```

### Bytes as &real;eal numbers

We now have positive and negative numbers, but there's a whole infinity of
numbers between 0 and 1. How do we tap into this range? As we have said before,
we only have 256 different values for a Byte, so we will have to find
strategies to use these values wisely. The most common way is through
floating-point, but floating-points are complicated.

#### Bytes as Fixed point

For now, we will look at the much simpler fixed point.

Counting from 0 to 255 was easy enough. What if we decided they were not wholes
but halves? Now we have 0, 0.5, 1, 1.5, 2... all the way up to 127.5; What if we
decided we are counting quarters, or eighths? This is just another filter of
interpretation.

We could combine the [Signed Byte](#signed-bytes) trick with this, and have
signed values that represent 8th: [-16, -15.75, -15.5, -15.25 .. -0.5, -0.25, 0,
0.25, 0.5 .. 15.25, 15.5, 15.75].

```illus: Example
For `163`, as a signed fixed-point with 5 signed integer binary digits and 3
fractional binary digits (i.e. made of 8<sup>th</sup>), we have already worked
out that it reads as `-93` as a [Signed Byte](#signed-bytes). If we consider it
made of 8<sup>th</sup>, we have -93/8 = `-11.625`. 
```

#### > Bytes as floating point...

<span id="bytes-as-floating-point">The floating-point representation will make
more sense later on, but I wanted to introduce it here, as it is heavily used
in all kinds of applications, and more tricky than most people realise. Don't
worry if you don't get the details, it's a folded section for a reason. If you
remember that floating points are a tricky representation, that's good
enough.</span>

One key idea behind this representation is that we usually care about precision
for small numbers, and not so much for large ones. For instance, over a
centimetre or an inch, I care about a millimetre. But over a kilometre or a
mile, not so much.

So we will try to spread our 256 values in such a way that we have many values
close together near 0, and fewer as we step away from 0.

Note there are several ways of representing floating point values, and C++
doesn't mandate a specific one. The model presented here is a simplification
of a miniature IEEE754 compressed over a single Byte. We will later assume that
floating point values follow the IEEE754 standard throughout this series as it
is the case for the overwhelming majority of modern software.

This representation breaks our 8 binary digits into 3 parts:
- The first digit is for the *sign* of the number: 0 for positive numbers, 1 for
  negative numbers.
- Then a few digits for something called the *Exponent*.
- And the remaining digits for what is called the *Mantissa*.

There are different format. For our purpose, we will choose:
- 1 binary digit (bit) for the sign,
- 4 bits for the Exponent,
- 3 bits for the Mantissa.

**The short version is that the number is computed as `sign`
2<sup>`Exponent`</sup> `Mantissa`**, but this is very imprecise. We will see
below it is much more complicated than this.

3 bits for the *mantissa* means that every 8 (2<sup>3</sup>) values, we will
double the space between our values when we step away from 0.

<svg width="100%" viewBox="0 0 680 200" xmlns="http://www.w3.org/2000/svg" role="img">
<title>Three exponent bands of an 8-bit float, each twice the width of the last</title>
<desc>A number line divided into three labelled regions I, II, and III, laid out edge to edge. Each region holds exactly 8 representable values, evenly spaced within it, but region II is twice as wide as region I, and region III is twice as wide as region II. The gap at each junction equals the new band's spacing, the moment the step size doubles.</desc>
<rect x="40.00" y="40" width="85.71" height="80" rx="6" fill="var(--illus-border)" fill-opacity="0.18"/>
<rect x="125.71" y="40" width="171.43" height="80" rx="6" fill="var(--aside-border)" fill-opacity="0.18"/>
<rect x="297.14" y="40" width="342.86" height="80" rx="6" fill="var(--pitfall-border)" fill-opacity="0.18"/>
<g stroke="var(--illus-label)" stroke-width="2">
<line x1="40.00" y1="50" x2="40.00" y2="120"/>
<line x1="50.71" y1="50" x2="50.71" y2="120"/>
<line x1="61.43" y1="50" x2="61.43" y2="120"/>
<line x1="72.14" y1="50" x2="72.14" y2="120"/>
<line x1="82.86" y1="50" x2="82.86" y2="120"/>
<line x1="93.57" y1="50" x2="93.57" y2="120"/>
<line x1="104.29" y1="50" x2="104.29" y2="120"/>
<line x1="115.00" y1="50" x2="115.00" y2="120"/>
</g>
<g stroke="var(--aside-label)" stroke-width="2">
<line x1="125.71" y1="50" x2="125.71" y2="120"/>
<line x1="147.14" y1="50" x2="147.14" y2="120"/>
<line x1="168.57" y1="50" x2="168.57" y2="120"/>
<line x1="190.00" y1="50" x2="190.00" y2="120"/>
<line x1="211.43" y1="50" x2="211.43" y2="120"/>
<line x1="232.86" y1="50" x2="232.86" y2="120"/>
<line x1="254.29" y1="50" x2="254.29" y2="120"/>
<line x1="275.71" y1="50" x2="275.71" y2="120"/>
</g>
<g stroke="var(--pitfall-label)" stroke-width="2">
<line x1="297.14" y1="50" x2="297.14" y2="120"/>
<line x1="340.00" y1="50" x2="340.00" y2="120"/>
<line x1="382.86" y1="50" x2="382.86" y2="120"/>
<line x1="425.71" y1="50" x2="425.71" y2="120"/>
<line x1="468.57" y1="50" x2="468.57" y2="120"/>
<line x1="511.43" y1="50" x2="511.43" y2="120"/>
<line x1="554.29" y1="50" x2="554.29" y2="120"/>
<line x1="597.14" y1="50" x2="597.14" y2="120"/>
</g>
<text x="82.86" y="32" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="15" font-weight="600" fill="var(--text)">I</text>
<text x="211.43" y="32" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="15" font-weight="600" fill="var(--text)">II</text>
<text x="468.57" y="32" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="15" font-weight="600" fill="var(--text)">III</text>
<text x="82.86" y="148" text-anchor="middle" font-family="IBM Plex Sans, sans-serif" font-size="13" fill="var(--text)">8 values</text>
<text x="211.43" y="148" text-anchor="middle" font-family="IBM Plex Sans, sans-serif" font-size="13" fill="var(--text)">8 values</text>
<text x="468.57" y="148" text-anchor="middle" font-family="IBM Plex Sans, sans-serif" font-size="13" fill="var(--text)">8 values</text>
<text x="82.86" y="166" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="12" fill="var(--muted)">width w</text>
<text x="211.43" y="166" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="12" fill="var(--muted)">width 2w</text>
<text x="468.57" y="166" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="12" fill="var(--muted)">width 4w</text>
</svg>

But that's not even half of the headache.

- The `sign` is simple enough, let's celebrate this.
- The `Exponent` has special values. Both it's minimum and maximum values as
  special.
- The other values of the `Exponent` that are less special have a "bias".
  Nothing romantic, it means that we have to subtract a specific value (the
  bias) from the raw number to know its value. For our format, we will choose a
  bias of 7. So if the raw value of the Exponent is 1, we should read the exponent
  as -6. If the raw value is 7, we should read it as 0. If the raw value is 14 (1
  less than the maximum value we can represent with 4 bits), we should read it as 7.
- The `Mantissa` is a [fixed point](#bytes-as-fixed-point) number. It is scaled
  based on its number of bits: if it has 3 digits, it is divided by
  2<sup>3</sup> (i.e. it represents 8<sup>th</sup>).
- If the `Exponent` raw value is not 0 (which is a special case mentioned
  above), the `Mantissa` should be read as if there was an additional digit set
  to 1 before it (implicit leading 1).

And then there are all the special cases.

```illus: Example
Let's see what it would give for our `163` example.

`163` in binary is `10100011`. If we split it according to our format, we would
get:
- The first bit for the sign: `1`, so our number will be negative.
- The next 4 bits for the Exponent: `0100` in binary, which is `4` in decimal,
  for the raw Exponent.
- The 3 last bits for the Mantissa: `011` in binary, which is `3`in decimal.

<svg viewBox="161 59 174 66" width="100%"
style="max-width:200px;display:block;margin:auto;">
  <rect x="169.068" y="60.056" width="156.785" height="63.788" fill="var(--bg, #0f1117)" stroke-width="1" style="stroke-width: 1px;"/>
  <line x1="267.302" y1="59.863" x2="267.302" y2="124.027" stroke-width="0.5" style="stroke-width: 0.5px; stroke: var(--text, #cdd4e0); transform-origin: 264.719px 91.946px 0px;"/>
  <line x1="189.018" y1="59.863" x2="189.018" y2="124.027" stroke-width="0.5" style="stroke-width: 0.5px; stroke: var(--text, #cdd4e0); transform-origin: 186.435px 91.946px 0px;"/>
  <line x1="326.019" y1="59.863" x2="326.019" y2="124.027" stroke-width="0.5" style="stroke-width: 0.5px; stroke: var(--text, #cdd4e0); transform-origin: 323.435px 91.946px 0px;"/>
  <line x1="169.018" y1="59.863" x2="169.018" y2="124.027" stroke-width="0.5" style="stroke-width: 0.5px; stroke: var(--text, #cdd4e0); transform-origin: 166.435px 91.946px 0px;"/>
  <line x1="158" y1="80.53" x2="337.999" y2="80.53" stroke="var(--text, #cdd4e0)" stroke-width="1" style="stroke-width: 1px;"/>
  <line x1="168.815" y1="123.974" x2="326.211" y2="123.974" stroke="var(--text, #cdd4e0)" style="stroke-width: 0.5px;"/>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle; white-space: pre;" transform="matrix(1, 0, 0, 1, -122.820297, -77.757935)"><tspan style="font-size: 16px;" x="301.732" y="175.393">1</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle; white-space: pre;" transform="matrix(1, 0, 0, 1, -102.548256, -77.757935)"><tspan style="font-size: 16px;" x="301.732" y="175.393">0</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle; white-space: pre;" transform="matrix(1, 0, 0, 1, -83.391724, -77.757927)"><tspan style="font-size: 16px;" x="301.732" y="175.393">1</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle; white-space: pre;" transform="matrix(1, 0, 0, 1, -63.677437, -77.757927)"><tspan style="font-size: 16px;" x="301.732" y="175.393">0</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle; white-space: pre;" transform="matrix(1, 0, 0, 1, -43.963165, -77.757927)"><tspan style="font-size: 16px;" x="301.732" y="175.393">0</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle; white-space: pre;" transform="matrix(1, 0, 0, 1, -24.248856, -77.757927)"><tspan style="font-size: 16px;" x="301.732" y="175.393">0</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle; white-space: pre;" transform="matrix(1, 0, 0, 1, -4.53457, -77.757927)"><tspan style="font-size: 16px;" x="301.732" y="175.393">1</tspan><tspan/><tspan style="font-size: 11px;"/><tspan style="font-size: 11px;"/></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle; white-space: pre;" transform="matrix(1, 0, 0, 1, 15.179707, -77.757935)"><tspan style="font-size: 16px;" x="301.732" y="175.393">1</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, &quot;Cascadia Code&quot;, &quot;Source Code Pro&quot;, Menlo, Consolas, monospace; font-size: 12px; text-anchor: middle; white-space: pre;" x="178.912" y="116.635">s</text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, &quot;Cascadia Code&quot;, &quot;Source Code Pro&quot;, Menlo, Consolas, monospace; font-size: 12px; text-anchor: middle; white-space: pre;" x="227.912" y="116.635">exponent</text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, &quot;Cascadia Code&quot;, &quot;Source Code Pro&quot;, Menlo, Consolas, monospace; font-size: 12px; text-anchor: middle; white-space: pre;" x="296.912" y="116.635">mantissa</text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, &quot;Cascadia Code&quot;, &quot;Source Code Pro&quot;, Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle; white-space: pre; stroke-width: 1px;" x="-122.82" y="-99.76"><tspan style="font-size: 16px; word-spacing: 0px; stroke-width: 1px;" x="178.912" y="75.635">1</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, &quot;Cascadia Code&quot;, &quot;Source Code Pro&quot;, Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle; white-space: pre; stroke-width: 1px;" x="-73.392" y="-99.76"><tspan style="font-size: 16px; word-spacing: 0px; stroke-width: 1px;" x="228.34" y="75.635">4</tspan></text>
  <text style="fill: var(--text, #cdd4e0); font-family: ui-monospace, &quot;Cascadia Code&quot;, &quot;Source Code Pro&quot;, Menlo, Consolas, monospace; font-size: 13px; text-anchor: middle; white-space: pre; stroke-width: 1px;" x="-4.535" y="-99.76"><tspan style="font-size: 16px; word-spacing: 0px; stroke-width: 1px;" x="297.197" y="75.635">3</tspan><tspan style="word-spacing: 0px; stroke-width: 1px;"/><tspan style="font-size: 11px; word-spacing: 0px; stroke-width: 1px;"/><tspan style="font-size: 11px; word-spacing: 0px; stroke-width: 1px;"/></text>
  <line x1="168.815" y1="59.974" x2="326.211" y2="59.974" stroke="var(--text, #cdd4e0)" style="stroke-width: 0.5px;"/>
</svg>

The raw exponent is neither 0 nor 15, so we read it by subtracting 7 from it. 
4 - 7 = `-3`.

Since the Exponent is not 0, we should read the Mantissa as a fixed point number
made of 8<sup>th</sup> and add a leading 1 before it. Three 8<sup>th</sup> is
`0.375`, and with a leading 1, we get `1.375`.

We can finally form the final result: - 2<sup>-3</sup> × 1.375 = - 0.125 × 1.375 = `-0.171875`.

So the value `163`, through the floating-point lens, is interpreted as
`-0.171875`.
```

Don't worry if you didn't follow everything there, it isn't important for now.

The subtlety and complexity of floating point numbers is astonishing, but
fortunately, their usage is simple. This makes them a double-edged sword: easy
to use and powerful... until we start to look at them from up close.

```aside: What that complexity buys us
While this representation is particularly complex, it has a great advantage:

Even our naive 1-4-3 format allows to represent values both positive and
negative with magnitudes as large as `240` (though near that magnitude
consecutive values are spaced 16 apart), or as small as `0.015625` (with a gap
of only about 0.002 between consecutive values at that scale).

Floating points should be used in situations where we accept and welcome this
property: It is precise around `0` but that precision degrades as the values
grow in magnitude.
```

### The many Faces of a Byte

```recap
That was 6 (or 8 if you went through the secret sections) different ways to look
at a single Byte. We are barely scratching the surface, but hopefully, you start
to see how a universe made of nothing else than numbers might not be boring
after all.

The concept behind these interpretations of a same number is **fundamental** for
programmers, and we will encounter it at every turn: it is the notion of
***semantics***: the specific meaning that the data encodes. 
```

Let's take a few minutes to experiment and play with the different
representations of a Byte we have discussed above.

```gadget
src: gadgets/byte-lens.html
height: 300
```

