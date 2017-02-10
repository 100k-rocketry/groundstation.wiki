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
This week Terrance and I worked on some of the logging together. We looked at using a library that converts JSON to CSV, but in the end we decided not to use it, because it added far too much complexity for a simple task (what took 40 lines of code using the library, setting up the exact way the JSON should be converted to CSV took 1 line of code without the library). We don't really need the flexibility that using the library offers. Additionally, the library entered the data in the CSV strangely: added headers to every single row.

I bought a mess of USB cables and an SD card this week, so we can get started actually using the Raspberry Pi. This should also aid in the development of the telemetry reading code, because we can easily mock the data coming in the USB port.

Additionally, it looks like the 'usb' library will be better suited than the 'serialport' library for data acquisition. Unsurprisingly, usb handles USB devices better than serialport.

###Plans
This week I have two things I would like to get done:

1. Write the telemetry reader and telemetry mocking code to read the data.
2. Get the Raspberry Pi set up (operating system installed, node.js set up, etc.)

###Problems
No major problems, although I'm not sure how we can verify that the USB device connected to the Raspberry Pi is actual data from the rocket, and not someone's phone or something. I don't think this should be an issue, because there should be exactly one device connected: the telemetry receiver.
