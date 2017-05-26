# Anisimova, Natasha
-------------------------------------
### Progress
We had our test launch this last weekend and it went great. Our telemetry was more accurate than the TeleMega. The team was able to find both the booster and the sustain-er in about 45 minutes compared to the hours or days they would usually spend out there. 

### Plans
We plan on taking out any additional filters that were in the code for the firmware. Taking this into account, we hope to get the hiccup fixed with the GPS and the timers that the packets were being sent in. The GPS sends packets when it has a connection, when it is below a certain height, and going below a certain speed. Once this is rewritten, I believe our project will be done.

### Problems
We had a hiccup with the sustain-er GPS (this was on the ECE team's side). While we were out there we created a plan for refactoring it with the ECE team.

### Answers to Questions
If you were to redo the project from Fall term, what would you tell yourself?
If I was to redo the project, I would definitely work more closely with the ECE team. They had to write a considerable amount of code that they were not expecting. It would have helped a lot if we had known that from the beginning. 

What's the biggest skill you've learned?
The biggest skill I learned was how to work in a large team of around 30 people. The amount of communication that has to happen is considerable.

What skills do you see yourself using in the future?
The skills I would use were working in a large team, as well as a small sub team. The technical writing skills will definitely follow me. Everything that I have learned about rockets since the beginning of this project, especially when it comes to the visualization of its data.

What did you like about the project, and what did you not?
I did not like having to rely on another sub team to make sure we could communicate with the rocket. The telemetry protocol kept changing. I enjoyed watching the rocket launches and seeing the visualization update in real-time.

What did you learn from your teammates?
I learned quite a bit about node.js, telemetry, and rockets.

If you were the client for this project, would you be satisfied with the work done?
I think I would be satisfied. This is the first year that the electronics and communication with the rocket has worked.

If your project were to be continued next year, what do you think needs to be working on?
For next year, I think that if they could have a live version of this website application with some serious security for launch codes, it would be great. Also, they could add a user interface for uploading height maps for areas that they will be launching from as well as satellite imagery. Uploading information about each sub team and possibly resume information would be good for competitions.

# Lee, Terrance
-------------------------------------
### Progress

### Plans

### Problems

# Morgan, Albert
-------------------------------------
### Progress
This week I helped Scott create a unit testing framework for the Avionics firmware.
Hopefully this will make the ECE team's code much more stable.

### Plans
I will continue to work with the ECE team for as long as I can to ensure that their code is as good as it can be.

### Problems
Writing unit tests for embedded code is hard. You can't just call printf when something goes wrong and check the output.
We have developed a system where we run the avionics firmware on a slightly different device that has a serial connection
so we can view some results over the serial terminal.

### Answers to Questions
#### If you were to redo the project from Fall term, what would you tell yourself?
We needed to work with the ECE team much earlier than we did.
First there, were some miscommunications about what parts of the code would be the responsibility of the software team (us) and which would be the responsibility of the ECE team.
This misunderstanding resulting in a lot of code being written at the last minute, and I'm still not happy about the quality of this code.
Second, even for the code that is not our responsibility, the ECEs could utilize us much more effectively.
Software engineers are trained to design and test large software systems, and although the ECEs are fine programmers, they are not software engineers.
I think we should have reined in our requirements in order to spend time lending our skills to the ECE team.

#### What's the biggest skill you've learned?
After the aforementioned issues with the ECE team, I believe that the biggest skill I've learned is how to effectively work in a large, multidisciplinary team.
I found that a lot of the electrical, computer, and mechanical engineers don't know what we do or what we can bring to the table, so it's important to make sure that our skills are known.

#### What skills do you see yourself using in the future?
I will definitely use my experience working with interdisciplinary teams in the future.
At my future job at Garmin, I'll be working on a product that is designed and built entirely on-site, from the hardware, to the operating system, to the application.
Being able to work effectively with different types of engineers will be invaluable.
Also, I got a lot of really great practice using Git.

#### What did you like about the project, and what did you not?
The best part of working on the rocket is that it is something that I am personally invested in.
The rocket is not some corporate project that I'm working on for free, it's the product of months of hard work of my fellow students.
However, because the project is almost entirely run and managed by students, there have been some problems with some inexperienced leadership.
Although, in general, the leadership has done a great job, a lot of plans and dates were made or changed at the last minute. Additionally, the software team seemed to be at the end of the proverbial grapevine with it came to receiving information about anything.

#### What did you learn from your teammates?
My teammates taught me the most valuable lesson of all... The lesson of friendship. Also, Natasha taught me how to do some simple tasks in Blender.

#### If you were the client for this project, would you be satisfied with the work done?
Yes. I already know that our client, Dr. Nancy Squires, is very excited to see how the software and avionics work out, because it will allow the rocketry team to track the rocket at much farther distances than was previously possible.

#### If your project were to be continued next year, what do you think needs to be working on?
There is some code that we wrote at the last minute because no one told us they were expecting us to write it.
This code controls the physical part of the groundstation.
The code lights up lights, sends arming and launch signals, and writes GPS data to the screen.
This component of the software is not nearly as well thought out and tested as the rest of the code,
and I believe that a team picking up our code next year should take a good hard look at it.
