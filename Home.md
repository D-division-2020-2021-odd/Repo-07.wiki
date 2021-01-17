# **INTRODUCTION OF RANGOLI BOT**
Rangoli is an art form, originating in the Indian subcontinent, in which patterns are created on the floor or the ground using materials such as coloured rice, coloured sand, quartz powder, flower petals, and coloured rocks. It is usually made during Diwali or Tihar, Onam, Pongal, Sankranthi and other Hindu festivals in the Indian subcontinent. It is made mostly during diwali. Designs are passed from one generation to the next, keeping both the art form and the tradition alive.[1]
The purpose of rangoli is to feel strength, generosity, and it is thought to bring good luck. Design depictions may also vary as they reflect traditions, folklore, and practices that are unique to each area. It is traditionally done by girls or women, although men and boys do it as well. Generally, this practice is showcased during occasions such as festivals, auspicious observances, marriage celebrations and other similar milestones and gatherings.
The tradition of Rangoli originated in Maharashtra state and slowly disseminated to other parts of India. Rangoli also known as Kolam in southern India, Chowkpurana in northern India, Mandana in Rajasthan, Aripana in Bihar, Alpana in Bengal. It is the ancient Hindu religious floor art.

# SETUP EXPLANATION:
The best part of this system is its interactive behavior with the haptic device which is carried out by using optical sensors of feedback. this feedback is processed and passed to Arduino placed on the agent through wireless medium for controlling the movement of the agent. Arduino is the open source physical computing platform based on simple microcontroller board and a development environment for writing software for the board. It is easy to implement, has a simple structure with huge functionality. Arduino is connected to wireless device ZigBee for receiving signal from the system through ZigBee shield. Johnson geared wheels are controlled by Arduino through dual H-bridge which accepts standard TTL logic levels and drive inductive loads such as motors. The system begins examining starting with one corner then onto the next in a straight manner as it may be. All the three wheel while it likewise locates the agent position at first glance with projected in layer 4. While scanning system compares layer 1 and layer 3 of multi layered approach. 

|SL NO|Components or parts used|Mechanism or working principle identified|
|---|---|---|
|---|Electronics /Mechanical|---|
|1|Arduino|They are able to read inputs light on sensors|
|2|H-Bridge|This allows the voltage o be flowing in any direction|
|3|Battery|It works on the oxidation and reduction reaction of the electrolyte with metals|
|4|wheels|Wheels reduce friction|
![rangoli design](https://www.researchgate.net/profile/Suman_Deb3/publication/286451406/figure/fig2/AS:391394230325250@1470327064111/Haptic-device-agent.png)
# How is Rangoli drawn?
A pinch of rangoli powder is taken using the index finger and thumb as the rangoli is the coarse powder of special soft white stone, which can flow freely when slowly released from the fingers.
## To make a Rangoli:
1. The surface is prepared by cleaning it thorough. The surface was smeared with cow dung or  
# USER INTERFACE:
In order to have initial command from user to the system, an interface is designed. The figure 6 shows the interface designed for such system. In
screen1 of the interface live video from the optical sensor of the canvas is shown through which the movement of the agent can be tracked. This
screen is layer4 of multilayered approach. In screen2 the user uploads the image. Then using canny edge detection the edges of the image are
extracted which replaces the browsed image. This is projected in layer3 of multilayered approach. After further processing the command for moving
the agent and to sprinkle color is send to Arduino. Using the Arduino interface some predefined set of instructions is burn on to haptic device, based
on the instructions in the Arduino the agent move accordingly and sprinkles color. The interface also has some operational manual keys to operate
the haptic device in case of any problem occurred during its runtime.
![rangoli design](https://vigyanashram.files.wordpress.com/2017/01/15970584_607500396108280_1883389441_n1.png?w=208&h=155)

# CONCLUSION AND FUTURE WORK 
Thus we can conclude that Rangoli is the most attractive design in our country. The graphics designed by this system are more accurate than humans.  The communication between the agent and the system is through wireless medium hence it can be accessed remotely. It will be easy for many to use the Rangoli bot machines as it will be automatedly machine. 
#  REFERENCES:
1. Rangoli website. [Online]. Available from URL: http://en.wikipedia.org/wiki/Rangoli, accessed on 12th Feb. 2015.
2. Yuxin Jing, et al. “ AndroRC: An Android Remote Control Car Unit for Search Missions” , in Systems, Applications and Technology
Conference (LISAT), 2014 , pp. 1 – 5
3. T. Gokyu, et al. “Development Of Wall Painting Robot” , in 13th ISARC, 1996, pp. 949-956
4. Ijeoma W. Muzan, et al. “Implementation of Industrial Robot for Painting Applications”, in International Symposium on Robotics and
Intelligent Sensors (IRIS), 2012 ,pp. 1329-1335
5. Jit Sengupta, et al. “Multilayered Optical Feedback for Controlling Haptic Devices”, International Journal of Computer Science and
Network, Volume 3, Issue 6 (online), 2014
6. Arduino, Arduino Leonardo [Online], Available: http://arduino.cc/en/Main/ArduinoBoardLeonardo, accessed on 10th Jan. 2015.
7. Zigbee,[Online], Available: http://en.wikipedia.org/wiki/ZigBee, accessed on 11th Jan.2015.
8. Dual H-bridge, [Online], Available: http://www.instructables.com/id/Arduino-Modules-L298N-Dual-H-Bridge-Motor-Controll/, accessed
on 10
th Jan. 2015.
