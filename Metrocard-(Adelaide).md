Metrocard is the smart-card ticketing system in use in Adelaide, Australia.  It is operated by Adelaide Metro.

Metrocards are Mifare DESFire EV1 cards, with one application, `0xb006f2`.

## File 0x02 - 0x06 ##

These contains records of the last transaction on the card.  The transaction record is rotated between different files, with the latest referenced by File 0x07.

## File 0x07 ##

All bytes are null except 0x14 which contains a pointer to the file currently in use. 

## File 0x08 ##

Contains text `HID ADELAIDE`