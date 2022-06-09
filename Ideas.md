# Overview 

Page with random cool ideas about improvements in VDK that we are not sure have a real market potential (need) or not ready enough to create good github issue 

# Ideas

## VDK IDE with Spyder 

Spyder is a free and open-source scientific environment written in Python, for Python, and designed by and for scientists, engineers and data analysts. It's also extensible, so maybe we can create a few plugins for spyder . It may go nicely with jupyter notebooks (you can run notebooks inside spyder)

##  Event Sensor 
Extensible service where you can install plugins (python) which act as sensor for events 
And if it detects something it will trigger output plugin (again). It should be based on asyncio or similar and scale to huge number of events. 

A lot of people now use lambda functions for that but what if you don't have AWS account or money or you are in closed enterprise environment. There does not seem to be some kind of sensor service 