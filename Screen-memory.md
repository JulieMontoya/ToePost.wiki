# Screen Memory

The PET's screen display is character-mapped, using a block of memory
located at &8000 to &83FF on a 40-column PET, extending to &87FF on an
80-column PET.  Each location in memory corresponds to a character
position on the screen; starting in the top left corner and with
addresses increasing linearly, from left to right across each column of
each row in turn.

This memory is implemented using two or four 2114 1024 * 4-bit static
RAM ICs.  It has multiplexers on all address lines and tristate buffers
on all data lines.  During the interval _after_ the CPU address bus
contents have been latched and _before_ a new address is ready, the CRTC
has access to it.

In order to fit 80 columns of 8 pixels within a scanline period lasting
only 64µs _including retrace_ and with the ability only to read _once_
per µs, the CRTC must read _two_ bytes at a time from screen memory.
Therefore, odd and even addresses are treated separately.

The screen memory thus has _four_ paths by which it may be accessed.  It
may be read by the CRTC on an even or an odd address; and it may be read
or written by the 6502.

## FAULTS

If the CRTC can read the contents of screen RAM, then characters will be
displayed on the screen.  If there is a problem with just even addresses
or just odd addresses, this will manifest in alternate columns.

If the CPU can write to screen RAM, then the screen will be cleared at
the beginning of the test.  Bits stuck at "1" will cause PETSCII
characters other than the expected ones to be displayed.  An address 
clash within the low-order bits will cause blocks of characters to be
repeated.

If the CPU can read from screen RAM, then the characters displayed on
screen will change during the first test.  If the CPU _cannot_ read from
screen RAM, then the characters displayed on screen will stay the same
during the first test.

## FIXING FAULTS

If you have a good vacuum desoldering gun and are confident in your
ability to use it, it should be possible to remove ICs intact.
Otherwise, you will have to use fine-tipped wire cutters to snip the
pins close to the body of the IC, and desolder each one separately.

.........|.........|.........|.........|.........|.........|.........|..
