Opal is the largest of two smart-card ticketing systems in use in Sydney, Australia.  It is operated by Transport for NSW (the state government).  The [official Android application](https://play.google.com/store/apps/details?id=au.com.opal.travel) can read these cards.

Opal cards are Mifare DESFire cards, with one application, `0x314553`.  All files are locked with the exception of file `0x07`, which is freely readable.

## Data structure of 0x314553 / 0x07 ##

This file is 16 bytes long (128 bits).

The bytes in this file are reversed (ie: little endian).  All offsets assume that you have already reversed the file in order to read it.

All fields described here are measured in bits, and the ranges are inclusive of the first and last bits.

First bit | Last bit | Length | Field description
--------- | -------- | ------ | -----------------
0         | 15       | 16     | Data checksum
16        | 19       | 4      | Number of times card has been used in week
20        | 20       | 1      | Automatic recharge enabled
21        | 24       | 4      | Last action type
25        | 27       | 3      | Mode of transport
28        | 28       | 11     | Last action: minutes since Opal Epoch
39        | 53       | 15     | Last action: days since Opal Epoch
54        | 74       | 21     | Card balance
75        | 90       | 16     | Transaction number
91        | 91       | 1      | Unknown; always 0
92        | 95       | 4      | 16th digit of card number
96        | 127      | 32     | Digits 7-15 inclusive of card number

* _Opal Epoch_ is 1st Jan 1980 at 00:00.

## Card Number ##

All card numbers start with `308522`.  Digits 7-15 of the card number are padded with zeros (bit 96-127), and then the 16th digit (bit 92-95) is appended to the end.

It is not possible to read the security code (extra four digits after the card number) from this record.

## Usage types ##

ID   | Description
---- | -----------
0x01 | New journey in progress
0x04 | Manly Ferry journey
0x07 | Journey completed
0x08 | Journey completed
0x0b | Tap-on reversal

* _Manly Ferry_ does not have a tap-off point, and you are immediately charged the full value of the fare on entering the boarding area.

## Modes of transport ##

ID   | Description
---- | -----------
0x00 | Rail (heavy)
0x01 | Ferry and Light Rail
0x02 | Bus