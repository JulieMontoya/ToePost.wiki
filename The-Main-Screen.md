![The Main Screen](https://github.com/JulieMontoya/ToePost/blob/main/screenshots/test_screen.png "The Main Screen")

The main screen is divided into several zones, as follows:

## CODE AND VARIABLES

This area is used for storing values, and also instructions.  Until we
have proved that page 01 of RAM is good, we cannot use the stack, lest
an incorrect return address be retrieved.  But once we have at least
some RAM available, we can simulate a call to and return from a
subroutine as follows:

+ Poke the address to which we want to return afterwards into a `JMP` instruction in RAM
+ Call the subroutine's entry point using `JMP` instead of `JSR`
+ The subroutine does its stuff
+ At the end, do a `JMP` to the aforementioned `JMP` instruction in lieu of an `RTS`.

This costs bytes and clock cycles, and requires even more care than
usual not to end up in an infinite loop. 

Similarly, until we have proved that page 00 of RAM -- which is
treated specially by the 6502 as a bank of extra registers which can
be used as pointers to memory locations --is good, we cannot use
this page.  But by poking addresses into existing instructions in
the `long, X` addressing mode, we are effectively creating a whole
new `(long), X` addressing mode, and so avoiding the need to update
many locations with every test cycle.

The meanings of this block of memory are as follows:
```
Location, hex | Name        | Type | Meaning
--------------|-------------|------|-------------------------------
8000          | bt_wr_pos   | var  | Write position
8001          | bt_rd_pos   | var  | Read position
8002          | bt_wr_ind   | var  | Index to write value
8003          | bt_rd_val   | var  | Read value
8004          | bt_signal   | var  | Error indication
8005          | bt_return   | code | Return from block test
8008          | bt_write    | code | Write value and EOR with self
8016          | bt_read     | code | Read value from memory
801C          | bt_alt_read | code | Read from alternative block
8022          | bt_restore  | code | Restore location to zero
8028          | dh_val      | var  | Hex value to display (2 BYTES)
802A          | dh_return   | code | Return from displaying hex
802D          | sc_dst_row  | var  | Scrolling destination row
802E          | sc_return   | code | Return from scrolling screen
8031          | sc_get_src  | var  | Get character from source row
8034          | sc_put_dst  | var  | Write character to dest'n row
803A          | dl_count    | var  | Time delay counter (3 BYTES)
803D          | dl_return   | code | Return from time delay
8040          | pr_return   | code | Return from printing result
8043          | errors      | var  | Error count (2 BYTES)
8045          | ws_free     | -    | Free space
```

In an emergency, some useful information may be obtained from the
characters visible in this area.

## RESULTS AREA

This area in rows 2-7 is used for displaying test results.  If an error
is detected, a message such as `MISREAD 0100 AS 01 WITH 01 IN 0120`
will be displayed on row 5 and also copied to the scrolling zone.

The code, variable and results occupy the first 256 bytes of screen
memory  (sometimes referred to herein as the _workspace_).  This memory
must be working for the test to have got this far.  The rest of screen
memory has _not_ been tested, except visually; and all the following is
subject to the whole of screen memory functioning correctly.

## BYTE MAP

This area starts on row 8 and occupies six full rows  (for 240
characters)  and part of a seventh  (for the last 16),  and indicates
the bytes within the page under test where any errors occurred.

The status of each location is shown as follows:

+ A **+** sign indicates a location which has passed.
+ **W** indicates a location which failed the write / readback test.
+ **R** indicates a location which failed the read test.
+ A space indicates a location yet to be tested.  

The block test will detect bits stuck at zero or one, and clashes within
address bits 0-7.

+ If a bit in some byte is stuck at zero, the write/readback test will fail on that bit in that location.
+ If a bit in some byte is stuck at one, the write/readback test will fail on that bit in that location and the read test will fail on that bit in that location when _other_ locations are tested.
+ If an address clash occurs, the read test will fail on the higher location.

An **address clash** is the name given to any fault which causes values
written to one location to be readable from a _different_ location.  An
example might be an address line stuck at zero or one.  If address line
A5 were stuck at 1, then any attempt to access a location whose least
significant address bits were 0xxxxx would actually be accessing the
location whose least significant address bits were 1xxxxx.  This would
mean that when hex 01 was written to location 0100, it would actually
be written to location 0120.  As long as that location was behaving
correctly, the write/readback test would pass; but then a misread would
occur at location 0120 when the 01 written ostensibly to 0100 appeared
at that address.  This would continue with 0121 misreading as 01 with
01 in 0101, and so on until 0100 misread as 01 with 01 in 0120.

It is possible to work out which address bit is the problem from the
distance between the addresses written and read.  This may be visible on
screen, at least for awhile; or can be calculated by exclusive-OR-ing
the addresses:

distance | W EOR R | Faulty address bit

If we have `MISREAD 01DF AS 01 WITH 01 IN 01FF` then
`0x01DF ^ 0x01FF = 0x0020` shows that there is a fault on address bit
A5.

Note that only address bits A0 to A7 change within one round of this
test.  Address bit A8 is tested twice, in both the stack and zero page
tests, when in each case a parallel read test is performed in the other
page; and address bits A9-A14 are tested in subsequent page tests with
parallel reads from page 00.

## BIT MAP

This area indicates which individual bits failed within _any_ byte in
the high (0400 - 07FF) and low (0000 - 03FF) 16K byte RAM banks.

The left-hand half of the bit map indicates bits which read back
incorrectly during the write / readback test.  For example, if the hex
value 01 was written to some location and read back as hex 41  (which is
incorrect in bit 6),  this would display **W** in position 6 in the
appropriate bank.

During the refresh test  (after the stack test),  bits which read as
1 which should have been 0 will cause an **F** to be displayed in the
appropriate position in the low bank  (because the memory being tested
is at addresses 0100-01FF).

The right-hand half of the bit map indicates bits which read as "1"
when expected to read as "0".

Since each of the  (8 in a 4016 or 16 in a 4032)  RAM chips is arranged
as 128 rows of 128 columns giving 16384 individual bits, each one
handles a single bit at 16K bytes' worth of addresses; so each position
within the bit map can be mapped directly to an IC, according to the
table below:

Bank \ Bit |   7 |   6 |   5 |    4 |    3 |    2 |    1 |    0
-----------|-----|-----|-----|------|------|------|------|------
high       | UA4 | UA6 | UA8 | UA10 | UA12 | UA14 | UA16 | UA18 
low        | UA5 | UA7 | UA9 | UA11 | UA13 | UA15 | UA17 | UA19 

## SCROLLING ZONE

Whenever an error message is displayed on row 5, rows 17-24 will be
scrolled up to rows 16-23 and a copy of the message, including the total
cumulative count of errors so far, will be made on row 24.  This should
allow trends to be spotted, even if individual errors are being found
too quickly to see each one.
