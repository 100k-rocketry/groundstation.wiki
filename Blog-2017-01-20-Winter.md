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
This week I finished the "event chain" part of the backend.
A new client connects via websockets, which fires an event.
That event attaches a new event handler to the telemetry packet receiver, which causes the receiver to send the data to that client every time a packet is received.
That, in turn fires a new event on the client side, allowing the backend to communicate with the frontend.

###Plans
The one critical part of the software that is still missing is the encoding of the telemetry packet received via USB.
We need to communicate with the ECE team to figure out what that is going to be.
Additionally, we should be getting some hardware this week that will allow us to run our software on its target platform.

###Problems
No problems with the software this week. Despite class being canceled on Monday, we managed to have our weekly meeting with everyone there on Tuesday. Scheduling my upcoming wedding around the launch might involve some low-margin-of-error travel plans, but I believe it will work out.