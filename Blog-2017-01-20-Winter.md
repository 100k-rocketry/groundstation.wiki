# Anisimova, Natasha
-------------------------------------
###Progress
We were finally able to meet with the rest of the team this Tuesday and schedule a regular meeting time with the TA. We also now have a solid launch rail group that will be working with us for the rest of the project.

###Plans
Currently working on getting a complete 3D model of the rocket from the rest of the team. Some parts are still being changed. Continue working on scaling the 3D environment for the web user interface.

###Problems
I had a family emergency come up this week. It involved me being away from the university for a few days.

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