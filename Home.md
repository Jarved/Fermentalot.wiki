# Welcome to the Fermentalot wiki!

On this wiki, I will try to describe the progress of my project. Not day-by-day, but some kind of progress.

Keywords:
[CDP Studio](https://cdpstudio.com/), [CDP Tchnologies on GitHub](https://github.com/CDPTechnologies), [OneWire Library](https://github.com/CDPTechnologies/OneWireIO) 

## About me
My name is Jarle, and I live in Bergen, Norway. I'm absolutely not a programmer or SW developer, but I've done some coding just for the fun of it, and I've used this to develop two controllers for my home beer brewing purposes. In both cases I've used an Arduino Mega 2560 board wiht some additions to control temperatures and do some logging of both the brew process, but also the fermenting. So, I might not be a complete newbie, but I do rely a lot of my experiments on blogs, tips and tricks from other users :-)

## My project - Background
When I started with my homebrewing hobby, I had this idea that it would be nice to be able to log the temperatures during fermenting. That was the basic idea. That quickly raised the question of 'why logging if you are not able to control it as well?', and from there the whole thing kind of escalated.

Using an Arduino Mega board, I connected some DS18B20 temperature probes, a relay board and a ethernet shield with a SD card slot. Then I re-wired the powercables in my GrainFather brewing machine so i could control the brewing process as well as the fermenting. The original control unit was removed (but still able to be used as a backup). This was all connected to an app on my phone by use of [Blynk](https://blynk.io/), enabling me to control and monitor the whole process from more or less anywhere in the world. That is not important at all during the brewing becaus you have to be there during the brew process, but the fermenting is important to monitor and control as it last a while, 10-14 days or more. 

From the initial single application controlling both the brewing and the fermenting, I later changed it to two applications. One for the brewing, and one for the fermenting of two brews simultaneously. Both setups are using pretty much the same HW setup. Over time I have been changing and experimenting a lot, and just now, only the fermenting controller are using [Blynk](https://blynk.io/) to control and monior the process. This works perfectly and have done so for a long time. The brewing process is now controlled localy without the Blynk connection.

![Blynk layout](https://github.com/Jarved/Fermentalot/blob/main/images/20201103_blynk_fermentalot_example.png)


## My project - Now
So, why change it? Well, dont have a good answer to that. Maybe because I could? I was trying to find a solution to create a dashboard and maybe change from Arduino to Raspberry Pi as the Raspberry have some features embedded (WiFi, HDMI, BLE etc). So, after some testing and searching, I stumbled over [CDP Studio](https://cdpstudio.com/). Have not heard of it before, and during the last 14 days or so, I've tested it for my purposes. And WOW - I'm impressed with that tool. From absolutely NO idea of how to do this in this development tool, to now having a working prototype - without a single line of coding (by me), is quite exiting!

![CDP Studio](https://github.com/Jarved/Fermentalot/blob/main/images/20201103_cdpstudio_blockdiagram.png)

![CDP Studio - GUI](https://github.com/Jarved/Fermentalot/blob/main/images/20201103_cdpstudio_gui.PNG)

## Used HW and SW
The following items are in use
* 1 x Raspberry Pi 3B+ 
* 3 x DS18B20 Temperature probes (Ambient, Fermentor 1 and Fermentor 2)
* 1 x Relay Board (4 relays)


This [OneWire Library](https://github.com/CDPTechnologies/OneWireIO) from is imported and used from the [CDP Technologies pages on GitHub](https://github.com/CDPTechnologies). 
