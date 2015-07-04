Metrocard is the smart-card ticketing system in use in Christchurch, New Zealand. It is operated by Environment Canterbury.

Metrocards are Mifare Classic cards.

## Sector 0x00 ##

This sector is freely readable.  Values are big-endian, shown in bytes.

Offset | Length | Description
------ | ------ | --------------
27     | 4      | Card number

## Sectors 0x01 - 0x0F ##

These sectors are protected.