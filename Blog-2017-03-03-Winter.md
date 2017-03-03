# Anisimova, Natasha
-------------------------------------
###Progress

###Plans

###Problems

# Lee, Terrance
-------------------------------------
###Progress

###Plans

###Problems

# Morgan, Albert
-------------------------------------
###Progress
This week we worked with the ECE team to figure out some inconsistencies with the telemetry protocol.
The things we figured out will actually make implementing the protocol much easier.
For example, the original protocol specified 16-bit floating point numbers (half precision floats),
but there are no libraries that I could find that work with half precision floats.
Also, I learned a lot about the USB protocol this week, and feel confident that I can proceed with the final implementation of the telemetry reader.
Additionally, I will research the viability of using my personal Arduino device to create a telemetry mocker to test the system with.

###Plans
This week I will finish the telemetry reader, and it will hopefully work with the output of the ECE team's groundstation.
I'm not too worried because everything in computer science usually works on the first try.
That was sarcasm. It does not.
When I am done implementing the protocol, we will need time with the actual hardware to identify and fix any bugs.

###Problems
Originally I planned to use a second Raspberry Pi to send mock USB data to the first Raspberry Pi which is running our software.
However, I this week I learned about the USB concepts of "hosts" and "devices". A computer, like a Raspberry Pi, is typically set up as a USB host, which you can connect devices too.
There is no easy way to hook two hosts up.
I believe that I can use my Arduino to act as a device instead of a host, but I will have to research that over the next week.