This seems to be possible, by changing the baud rate to 100,000 (0x13?) (reg 0x02?)
and doing some irregular things.

0xFF 0xFF:
Set address to 0xFF and read(1)
