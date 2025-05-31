Welcome to the ToePost wiki!

# Quick Start

Build ToePost, or download one of the provided [ROM images](https://github.com/JulieMontoya/ToePost/tree/main/images)
and burn to a 2716 EPROM.

Insert the EPROM you just programmed in place of the EDITOR ROM of the PET under test.

Switch on the PET.

First, the screen will be _mostly_ cleared; save for the first 256
locations, which will be initialised with &00.  This renders on screen
as @ signs in rows 0-5 and the first 16 columns of row 6.

The value in each location in turn will be read, increased and written
back; then the program will pause for some milliseconds before repeating
the read, modify, write process.  The value expected to be read back
will be written to every column in row 8 of the screen.

If the screen memory is working correctly, the effect will be for the
first six-and-a-bit rows of the screen to cycle slowly through the full
256 possible PETSCII characters, with a copy of the same character on
the ninth row.

Once the screen returns to all @ signs in the first rows, the ninth-row
copy will be erased and there will be a pause for a few seconds.  Then
the @ signs should appear to flicker in turn as the integrity of this
memory is being tested.

Next the screen will clear.  Some junk will be visible in the top two
rows, followed by the message `workspace ok` in the third row, and the
stack test will begin.

During the stack test, a + sign will be printed for each location
successfully tested, starting in the ninth row of the screen.  Any
errors encountered will be written to the sixth row of the screen;
then the bottom eight rows of the screen will be scrolled upwards,
with a copy of the sixth row at the end.  This test is proving the
integrity of the stack and that there are no address clashes between the
stack and zero page.

If the stack test passes, the message "STACK OK" will be appended
to the third line; otherwise, it will show "STACK FAILED" and a count
of errors.

After another pause, the refresh test will be performed.  This is
proving that the stack contents are still all zero after the pause
(running a tight loop; during which time, the memory would have had long
enough to decay if it was not being refreshed by the hardware.  During
the actual memory test, memory locations were being accessed frequently
enough to cause implicit refreshing.  The delay loop does not access
enough addresses frequently enough to do this across all rows).

The message "REFRESH OK" or "REFRESH FAILED" and an error count will
be shown on the fourth line of the screen.

After a further pause, zero page will be tested in the same way as the
stack, looking for address clashes with the stack.

**By this point, it should be possible to run other test programs.**

After testing the stack and zero page, the next phase of testing
involves testing pages &02, &04, &08 and so on up to &40 against page
&00.  An address clash is to be expected on a machine with less than
32KB of memory, as page &40 will clash with page &00 on a 16KB PET
and page &20 will clash with page &00 on an 8KB PET.  If there were
such a thing as a 4KB PET, page &10 would clash with &00.

The final phase of testing involves testing pages &02, &03, &04 and so
on up to &3F  (on a 4016)  or &7F  (on an 4032)  in isolation without an
address clash test.

.........|.........|.........|.........|.........|.........|.........|..
