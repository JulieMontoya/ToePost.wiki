The testing strategy employed is as follows.

First, prove that an area in screen memory  (which is implemented on
the PET as static RAM, and thus _slightly_ less prone to failures) is
sound.

Second, use this known good memory as a workspace to hold data and
instructions while testing the stack and zero page.

Third, step through the rest of memory, testing it.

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

