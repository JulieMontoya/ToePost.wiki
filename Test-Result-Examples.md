# Test Result Examples

Illustrated below are some test results with a real "4032" (actually an
upgraded 4016) working correctly and with deliberately-induced faults.

_All pictures were kindly supplied by Colin._

## A Working PET

### The Visual Test

The first test in the sequence should create a changing pattern on the
screen by reading back values already in screen memory, increasing by
one and writing them back.  If the 6502 is unable to read from the
screen memory, this will create a static pattern depending on what is
read from those locations.

### The Workspace Test

The next test tests a chunk of 256 bytes of the screen memory, which we
can subsequently use as a workspace. This will allow us to manage
without a stack (ordinarily needed for subroutine calls and super
temporary storage) or zero page (ordinarily needed for certain
addressing modes) until we have proved pages 01 and 00 respectively to
be good.

As long as the first 256 bytes of screen memory are behaving correctly,
we can use this space to store variables and code (in the first two rows
of the screen) and display test results.

If the rest of the screen memory is behaving correctly, rows 8-15 will
be used to show progress of the test; and rows 16-25 will be used as a
scrolling text window, showing copies of the most recent error messages.

![The workspace test](https://github.com/JulieMontoya/ToePost/blob/main/screenshots/PXL_20250610_181108409.jpg "The workspace test")
This shows the workspace test actually in progress.  Because this is the
screen memory, the values in these locations will cause characters to be
displayed on the screen. The "d" visible in this picture, in row 4,
column 1, shows that the hex value 04 has been written to location
(hex) 80a1 and must have been correctly read back; locations 80a0 down
to 8000 and 80a2 up to 80ff will then be tested in turn to make sure
they still contain all zeros.

### If the Workspace Test Passes

If the workspace test passes, then the screen will be cleared and some
code will be copied to the workspace.  This code, and therefore its
behaviour, can be altered by poking in values.  Together with some
variables, so we do not need to keep all values in registers but can use
`STA` / `STX` / `STY`, it occupies most of rows 0 and 1.

Calling a subroutine without using the stack entails poking the return
address into a `JMP` instruction in the workspace, which we can `JMP` to
at the end in lieu of `RTS`.

Indirect addressing can be simulated without using zero page by poking
addresses into absolute-mode instructions in the workspace.  To avoid
the need for frequent updates, we can use `long, X` instructions and use
the X register as an offset into the page under test.

### The Stack Test

Addresses hex 0000 to 01FF are initialised with all zeros. Each address
from 0100 to 01FF is tested in turn.  The test consists of storing the
hex values 01, 02, 04, 08, 10, 20, 40 and 80 in turn, in that location,
and for each value testing:
+ That the value is read back properly.
+ That every _other_ location in the range 0100 to 01FF reads 00.
+ That every location in the range 0000 to 00FF reads 00.

If the value written is not read back correctly, **W** is displayed in
the byte map (rows 8-14) and in each position in the low bank left-hand
bit map where the value read differed from the value written.  An error
message such as `WRITE ERROR 0120 WROTE 01 READ 21` is displayed, along
with a cumulative count of errors so far.  The location is restored to
00 and testing continues from the next location with 01.

If a non-zero value is read from any location besides the one written
to, **R** is displayed in the byte map and in each position in the
low bank right-hand bit map where ones were seen.  An error message such
as `MISREAD 0180 01 WITH 01 IN 0100` is displayed, along with a
cumulative count of errors so far.  The location written is restored to
00 and testing continues from the next location with 01.

Locations in the range 0100 to 01FF (except the location written to) and
the whole range 0000 to 00FF (including the location having the same low
order byte of its address as the one written to) are searched for
extraneous ones.  If all 511 (decimal) locations read zero, that bit of
that byte is deemed to have passed. **+** is displayed in the byte map
if the character already there is a space  (so as not to trample on any
existing error markers) and the test is repeated with the next value.

After either a pass or the returning `JMP` from the `scroll_screen`
subroutine, we restore the location under test to 00 and move on to the
next location, starting with a value of 01.

### The Refresh Test

During the intensive testing of the stack page, enough different memory
locations were being accessed to cause refreshing of the whole of the
memory space.  This means that if there was a problem with the PET's
refresh counter, which forces refreshing of locations not being accessed
by the CPU, it would not be seen.

However, during the pause for photography after the stack test, the 6502
was executing a tight loop just 18 bytes long and accessing data in only
three other addresses. Sufficient time has elapsed for some locations
to have changed _unless_ the refresh counter was running and its
tristate buffers were working.

The refresh test does not mark any passes or failures in the map, but
_does_ count any errors and displays **F** in the left-hand low bit map
where extraneous ones were detected.  It is not expected to behave
deterministically.

### After the stack and refresh tests
![After the stack and refresh tests](https://github.com/JulieMontoya/ToePost/blob/main/screenshots/PXL_20250610_181157051.jpg "After the stack and refresh tests")
Rows 8-13 and the first 16 character positions of row 14 are the
**byte map** and indicate memory locations tested.  Untested locations
are blank.  A "+" sign indicates a pass. A "W" indicates a **W**rite /
readback error. An "R" indicates a **R**read error.

The four sets of numbers 0-7 displayed in inverse at the ends of rows
14 and 15 are used to indicate faults in those bits in the high and
low 16K banks; which can be mapped to ICs UA4-19, as shown below:

Bank \ Bit |   7 |   6 |   5 |    4 |    3 |    2 |    1 |    0
-----------|-----|-----|-----|------|------|------|------|------
high       | UA4 | UA6 | UA8 | UA10 | UA12 | UA14 | UA16 | UA18 
low        | UA5 | UA7 | UA9 | UA11 | UA13 | UA15 | UA17 | UA19 

The positions on the left will change to W if a write / readback error
is detected in the corresponding bit in any location in the
corresponding bank; and, in the refresh test only, F if a refresh
fault is detected in the corresponding bit in any location.

The positions on the right will change to R if a read error is detected
in the corresponding bit in any location in the corresponding bank;
or, where applicable, in the alternate bank.

### After the zero page test
![After the zero page test](https://github.com/JulieMontoya/ToePost/blob/main/screenshots/PXL_20250610_181238057.jpg "After the zero page test")
By this point, we can be reasonably confident that we have a mostly
working machine. Certainly the beginning of screen RAM must be good,
and not clashing with pages 00 or 01, or else the program would have
crashed. We have also proved that page 01, which is used for the 6502
stack, is good; page 00, which is used in various instructions as a
kind of extended register set, is also good; there are no clashes
between these pages; and the memory refresh counter and its associated
tristate buffers are working properly.

However, we have not yet tested the majority of the PET's memory; and
we have only tested for address clashes in the low-order address bits
A0-A7. 

### Testing for address clashes
![Testing for address clashes](https://github.com/JulieMontoya/ToePost/blob/main/screenshots/PXL_20250610_181313294.jpg)
Pages 02, 04, 08, 10, 20 and 40 are tested in turn for address clashes
with page 00.  Such a fault would indicate a problem with one of the
high-order address lines A8-A14.  Unpopulated memory locations read
back as the high-order byte of their addresses, so this test will
indicate how much memory is fitted.

Memory size | Pass | Fail
------------|------|------------
32K         |  All |       None
16K         |   20 |         40
8K          |   10 |     20, 40
4K          |   08 | 10, 20, 40

Faults in the high bank may cause 32K to test as 16K and 8K as 4K.

### Page-by-page memory testing
![Page-by-page memory testing](https://github.com/JulieMontoya/ToePost/blob/main/screenshots/PXL_20250610_182021618.jpg)
Each page from 02 to 7F is tested in turn for stuck bits and address
clashes within the page.

### Testing the upper 16K
![Testing the upper 16K](https://github.com/JulieMontoya/ToePost/blob/main/screenshots/PXL_20250610_185304693.jpg)

### Finished!
![Finished!](https://github.com/JulieMontoya/ToePost/blob/main/screenshots/PXL_20250610_192234876.jpg)
The PET has had its screen memory and program memory tested for stuck
zeros, stuck ones, address clashes and refresh faults, and passed all
the tests.

## A Memory Fault

These photographs show a PET with a faulty 4116 DRAM IC in position
UA6, which corresponds to bit 6 (hex 40) in the upper 16K bank (hex
4000 to 7fff).

### Address Clash Test Failure
![Address Clash Test Failure](https://github.com/JulieMontoya/ToePost/blob/main/screenshots/PXL_20250611_152228018.jpg "Address Clash Test Failure")
Here we have tested for address clashes between page 40 and page 00,
and at every location we had a write failure. We wrote 01 to the
location under test but read back 41. After this, we wrote a W in the
map of locations tested, restored 00 to the location under test and
moved straight on to the next location. The W in position 6 of the high
bank shows that only this bit failed.

Referring to the above table, this suggests UA6 could be faulty.  (Or
this could be a 16K machine; in which case, this result is to be
expected.)

### Page-by-page Test Failure
![Page-by-page Test Failure 1](https://github.com/JulieMontoya/ToePost/blob/main/screenshots/PXL_20250611_155522355.jpg "Page-by-page Test Failure 1")
Here we have tested pages 40 and 41, and in each case found an error in
every one of the 256 locations in the page; bringing the cumulative
error count up to 768 decimal = 0300 hex.

![Page-by-page Test Failure 2](https://github.com/JulieMontoya/ToePost/blob/main/screenshots/PXL_20250611_155537451.jpg "Page-by-page Test Failure 2")
Here we have tested page 42, again with errors in every location.

![Page-by-page Test Failure 3](https://github.com/JulieMontoya/ToePost/blob/main/screenshots/PXL_20250611_160817093.jpg "Page-by-page Test Failure 3")
By the time we have reached the end of page 7f, we have a grand total
of hex 4100 errors; of which 100 occurred when testing page 40 for
address clashes against page 00, and a further 100 occurred in each
page from 40 to 7f. The errors involved only bit 6 in the high bank.

This indicates that the fault almost certainly involves UA6; either the
chip is bad, or there could be a poor connection on one or more of its
pins (the latter would be more likely if the fault did not involve a
round number of memory locations; a multiple of 100 or 80 suggests a
more consistent fault).

.........|.........|.........|.........|.........|.........|.........|..
