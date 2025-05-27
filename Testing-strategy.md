# Testing Strategy

The testing strategy employed is as follows.

First, prove that an area in screen memory  (which is implemented on
the PET as static RAM, and thus _slightly_ less prone to failures) is
sound.

Second, use this known good memory as a workspace to hold data and
instructions while testing the stack and zero page.

Third, test for address clashes between zero page and pages &02, &04,
&08 and so on up to &40.  This would indicate a problem with the 
high-order bits of the address bus.  On a PET which is working properly
but has less than 32KB of RAM fitted, the first unpopulated page will
clash with zero page.

Last, step through the rest of memory, testing each page on its own.

## Testing the Workspace

The workspace is an area at the beginning of the PET's display memory.
This is implemented in static RAM; which is slightly less prone to
failure as unlike dynamic RAM, no refreshing is required.

In pseudocode, it might look like:
```
for x = &00 to &FF
    for y = &00 to &07
        a :=  [bits_lh + y]
        [wkspace + x] := a
        a := a eor [wkspace + x]
        if a ne 0 then
            goto wst_fail
        fi
        s := x
        for x = s - 1 to &00
            a := a or [wkspace + x]
            if a ne 0 then
                goto wst_fail2
            fi
        for x = s + 1 to &FF
            a := a or [wkspace + x]
            if a ne 0 then
                goto wst_fail2
            fi
        x := s
    a := &00
    [wkspace + x] := a
```
The test for zeros elsewhere in memory is complicated by the inability
to compare an index register against a stored value.  Ordinarily, we
could do something like
```
    LDX #0
.test1
    CPX forbidden_value
    BEQ _test1_p        \ skip test
    \ do some test
._test1_p
    INX
    BNE test1
```
but here we cannot rely on any memory location in which to store the
value of X we must skip.  Fortunately, we _can_ use the  (otherwise-
redundant)  stack pointer to store the value of X temporarily; and then
we can search separately backwards from just _before_ there towards
&00, and forwards from just _after_ there towards &FF.

Here is the annotated code for the workspace test:
```
.wkspace_test
    LDX #0
    LDY #0              \  Y => character to store
._wst1
```
Here we are going to write a value -- which we read from a table of bit
values, using Y as an offest -- to memory, read it back and EOR it
with itself.  If the memory location is working properly, the result
will be zero.  Otherwise, we display an error report.

```
    LDA bits_LH, Y      \  Get byte with bit Y set
    STA wkspace, X
    EOR wkspace, X      \  EOR back byte just written with itself
    BEQ _wst2           \  Pass if result is 0
    JMP wst_fail
```
By this point, we know that bit of that byte reads back correctly.  Now
we have to make sure every other location still reads back as zero; if
there is an address clash or stuck bit, that will cause the wrong value
to be read.
```
._wst2
    TXS                 \  Copy X into stack pointer
    CPX #0              \  TXS does not set Z or N flags on NMOS
    BEQ _ftz1           \  Skip backward test if X=0
```
Now we copy X into the stack pointer  (it has no other use, until we
have a usable stack).  If X is zero  (note: we have to test for this
explicitly, as `TSX` does not set the **Z** flag on the NMOS 6502 used
in the PET)  then we skip this test altogether.

Otherwise, we test backwards for zeros.  First, we decrease X by 1, and
compare it with &FF  (which is what we would get if X had been zero)  to
see if we have finished the backwards test.
```
._btz1
    DEX                 \  Next location backwards
    CPX #&FF            \  Make sure we have tested location 0
    BEQ _btzp
```
If X contains anything other than &FF, then we need to test that
location still contains &00.  So we logic-OR its contents with the
accumulator.
```
    ORA wkspace, X      \  Pick up any ones
    BEQ _btz1
```
If after this operation the accumulator still contains zero, then we go
back and either test another location, or jump to the next test.
Otherwise, we fall through and jump to print a failure message.
```
    JMP wst_fail2
._btzp
    TSX                 \  Retrieve original X
```
This is where we arrive if we decreased X all the way down to &00 and
then &FF; meaning every location below the one we wrote to is still
zero.  Now we retrieve the original value of X and begin testing
forwards, until we have tested location &FF.  Note that each pass
begins wih an **INX** instruction, so as never to test the location
we wrote to.
```
._ftz1
    INX                 \  Next location forwards
    BEQ _ftzp           \  Exit when X reaches 0
    ORA wkspace, X      \  Pick up any ones
    BEQ _ftz1           \  Go again if all good
    JMP wst_fail2
```
Again we logic-OR the stored value with the accumulator, and either go
back and read another location, or fall through and jump to an error
report.
```
._ftzp
    TSX                 \  Retrieve original X
    INY                 \  Next character
    CPY #8
    BCC _wst1
```
This is where we branch to if we reached the top of the workspace
without encountering any ones.  We copy the stack pointer back into X;
increase Y; and if Y is less than 8, we repeat the test with a new
value stored in the location under test.
```
    LDA #&00
    TAY                 \  Also restart from Y=0
    STA wkspace, X
    INX                 \  Next position in memory
    BNE _wst1           \  Next position in workspace
```
After testing that each bit in that location can be written and read
back successfully, and no other location contains anything but zero, we
write zero back to that location and move on to test the next location.

## The Block Test

Once we have proved the integrity of the workspace, we can use it to
store values and instructions; and we can change the operands of those
instructions.  Not only can we call subroutines -- more clunkily than if
the stack were available, and we must be very careful never to attempt
to call such a subroutine from within itself, but this is still better
than before -- by poking the return address into a **JMP** instruction
in the workspace, but we can even implement a crude form of indirect
addressing by poking the address of the operand into almost any
instruction (**LDA**, **STA**, **AND**, **ORA**, **EOR**, **CMP**,
**ADC** or **SBC**) in an absolute addressing mode.

The code below will first be copied to the workspace:
```
.bt_wr_pos
    BRK                 \  Will hold write position
.bt_rd_pos
    BRK                 \  Will hold read position
.bt_wr_ind
    BRK                 \  Will hold index to value written
.bt_rd_val
    BRK                 \  Will hold value read
.bt_signal
    BRK
.bt_return
    JMP catch_groove    \  Overwritten with return address
.bt_write
    STA dummy, X        \  Store byte in test location
    EOR dummy, X        \  Read back and EOR with itself
    BCC bt_wr_wb       \  Relative branch will survive relocation
    JMP _bkt2
.bt_wr_wb
    JMP wb2
.bt_read
    ORA dummy, X        \  Pick up any ones in test location
    JMP _bkt5           \  Continue block test routine
.bt_alt_read
    ORA dummy, X        \  Pick up any ones in alternative location
    BCC bt_ar_rf        \  Relative branch will survive relocation
    JMP bkt6a           \  Continue block test routine
.bt_ar_rf
    JMP catch_groove    \  Should never get called
    \ JMP rft_2           \  As it probably should be
.bt_restore
    STA dummy, X        \  Store byte in test location
    JMP _bkt9           \  Continue block test routine
.dh_val
    BRK                 \  Will hold (low byte of) value to display
    BRK                 \  Will hold high byte of value to display
.dh_return
    JMP catch_groove    \  Overwritten with return address
.sc_dst_row
    BRK                 \  Will hold destination row for scroll
.sc_return
    JMP bt_resume       \  Back to block test
.sc_get_src
    LDA dummy, X        \  Will hold source address for scroll
.sc_put_dst
    STA dummy, X        \  Will hold destination address for scroll
    JMP scroll_5        \  Part of scroll routine
.dl_count
    BRK
    BRK
    BRK
.dl_return
    JMP catch_groove    \  Overwritten with return address
.pr_return
    JMP catch_groove    \  Overwritten with return address
.errors
    EQUW 0              \  Error counter
```
The BRK instructions assemble to the opcode &00, and will be used as
variables for storing values.  Some of the addresses within these
instructions will be overwritten during the course of the program.

Here is the annotated code for the block test:
```
.block_test
    STX bt_write + 1    \  Write a byte, then ...
    STY bt_write + 2
    STX bt_write + 4    \  ... Read back and EOR with accumulator.
    STY bt_write + 5
    STX bt_read + 1     \  Read a byte and OR with accumulator
    STY bt_read + 2
    STX bt_restore + 1  \  Write a byte, for restoring original value
    STY bt_restore + 2
    LDA #&01            \  To distinguish &61 from &21
    STA bt_signal
    LDA #&00
    TAX                 \  X => offset into block
    TAY                 \  Y => bit to set while testing
```
On entry, X must hold the low byte and Y must hold the high byte of the
beginning of the 256-byte block under test.  (Though the code is written
in such a fashion as to be agnostic towards page alignment, if needed.)
We poke this address into the operand fields of instructions in the
workspace.
.........|.........|.........|.........|.........|.........|.........|..
```
.wipe_block
    TXA                 \  X=0 on entry
    CLC                 \  C=0 => bt_write returns to wb2
._wb1
    LDA #&00
    JMP bt_write        \  Write at offset X in test block
.wb2
    LDA #space          \  Wipe out block test map
    STA bt_map, X
    INX                 \  Next location
    BNE _wb1            \  Keep going until X gets back to 0
._wb_3
    STA row5, X         \  Wipe out error message on row 5
    INX                 \  Next column
    CPX #40  
    BCC _wb_3           \  Keep going till column 39
    LDX #&00
```
Here, we write all zeros to wipe out the block of memory under test,
while writing spaces to the screen where the main results map will be
drawn; then we write a row of 40 spaces over any error message that may
have been present on row 5.  

The actual code at `bt_write` reads thus:
```
.bt_write
    STA base_addr, X    \  Store byte in test location
    EOR base_addr, X    \  Read back and EOR with itself
    BCC bt_wr_wb        \  Relative branch will survive relocation
    JMP _bkt2
.bt_wr_wb
    JMP wb2
```
with the `base_addr` already having been poked into these instructions.
If the Carry flag is clear, execution will resume at `wb2`; if the Carry
flag is set, execution will resume at `_bkt2`.  This allows the same
code to be called from two different places, and continue execution from
where it left off.
```
._bkt_0
    LDA #bt_resume MOD 256
    STA sc_return + 1
    LDA #bt_resume DIV 256
    STA sc_return + 2
```
Here we are supplying a return address for the `scroll_screen`
subroutine which will be called when an error message is printed and
the screen scrolled.
```
._bkt1
    SEC                 \  C=1 => bt_write returns to _bkt2
    STY bt_wr_ind       \  Store index so as to be able to resume
    LDA bits_LH, Y      \  Get byte with relevant bit set
    JMP bt_write        \  Write at offset X, read back and EOR
._bkt2
    BEQ _bkt3           \  Pass if result is 0
    EOR bits_LH, Y      \  Undo the EOR
    STA bt_rd_val
    JMP bt_rdbk_fail
```
Here we begin by setting the Carry flag, so that the subroutine at
`bt_write` will return to `_bkt2`; and storing the contents of the Y
register, which is an index to the bit being tested, in `bt_wr_ind`.
We then get the relevant byte value from the table into the accumulator,
and call `bt_write` to write the value to the memory location specified
by an offset given in the X register, read it back and EOR the value
read back with the contents of the accumulator.  
```
._bkt3
    LDA bt_map, X       \  Check for a space in the map
    CMP #space
    BNE _bkt_3a
    LDA #&2B            \  PETSCII "+"
    STA bt_map, X       \  Write test passed
```
If the map is empty at the current write position, then we print a +
sign to indicate a pass; otherwise, we leave any failure marker there.
Note that the + may get overwritten with an R or X later.
```
._bkt_3a
    STX bt_wr_pos       \  Save current write position
    LDX #&00            \  Begin reading at offset 0
    TXA                 \  Begin with &00 in accumulator
._bkt4
    STX bt_rd_pos       \  Save current read position
    CPX bt_wr_pos       \  See if this is the byte we need to skip
    BEQ _bkt6
    JMP bt_read
._bkt5
    STA bt_rd_val
    BEQ _bkt6           \  Pass if contents = 0
    JMP bt_misread
```
Now we can save the current write position to memory and do a **CPX**
against, we don't have to do the back-and-forth dance we had to do in
the earlier test stages; we can make a single pass and skip the write
position.
```
._bkt6
    SEC                 \  That CPX will have trashed the Carry flag!
    BIT bt_alt_read + 2 \  See if alternative block >= &80
    BMI _bkt6b          \  Skip reading alternate block if so
    JMP bt_alt_read     \  Test for zero in alternative block
.bkt6a
    STA bt_rd_val
    BEQ _bkt6b
    JMP bt_alt_misread
```
Note that we always test the corresponding location in the alternative
block.  After all, this is precisely where we would expect an address
clash to manifest.
```
._bkt6b
    INX                 \  Next position in block
    BNE _bkt4           \  Keep going till X = 0
    LDX bt_wr_pos       \  Retrieve write position in X
    INY                 \  Next bit
    CPY #8
    BCC _bkt1           \  Keep going for all 8 bits
```
If no misreads occurred in either the same block or the alternative
block, then we move to the next position and search again for non-zero
values; and so on for the entire block.  When the whole block has been
searched, we increase Y, and keep going until Y reaches 8, after which
we will have tested every bit in the byte at the write position.
```
.bt_resume
    LDA #&00            \  Put back the 0 that was there originally
    TAY                 \  And start with Y=0
    JMP bt_restore
._bkt9
    INX                 \  Next position in memory
    BNE _bkt1
    JMP bt_return       \  Return to supplied address
```
After _either_ successfully testing all 8 bits in the byte _or_ resuming
from an error, we restore the original zero in the write position and
move on to the next location.  After testing every location, we jump to
the return address supplied earlier.
