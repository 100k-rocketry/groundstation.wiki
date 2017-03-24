# Anisimova, Natasha
-------------------------------------
### Progress

### Plans

### Problems

# Lee, Terrance
-------------------------------------
### Progress

### Plans

### Problems

# Morgan, Albert
-------------------------------------
### Progress
This week I worked out some kinks with the server.
It turns out that in order to get the data correctly from the /dev/ACM0 device,
we need to make sure that the device is in 'raw' mode.
If it isn't in raw mode, then the operating system will try to do some processing before the bytes get read.
For example, the byte 0x04 is 'end of transmission', and if a 4 gets sent over the serial port,
then the operating system will think that the transmission has ended and we will never get the '4'.
Besides that, I cleaned up and refactored some of the code in data.js and worked on the end of term capstone documentation.

### Plans
Over spring break, I hope to expand the testing suite and recovery functions to do sanity checks in addition to looking for packet start bytes.
Currently, it's easy for packets to become misaligned and get bad data, but if we do some basic sanity checks on the actual data coming in, we should be able to enter recovery mode in more situations and prevent this.

### Problems
No significant problems arose this week.