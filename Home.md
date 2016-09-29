##Welcome to the WirelessHydroponics wiki!

<strong>The Aim is to create a hydroponics system, autonomous but controllable from from a web and/or app interface, information about the state of the Hydroponics systems is delivered to the user in real-time, and they have the ability to effect changes to the system in real-time. A webcam interface will be created so the user can see the hydroponics system in real-time when they are away</strong>

<center>Block Diagram</center>
![Block Diagram](https://github.com/noxiddd/WirelessHydroponics/blob/master/WirelessHydroponics.png)

Block Diagram->2
This shows a more detailed view of how the system works, without being too technical, the sensor send data to arduino via PHP, and send it to client via web, who has control over the actuator.
![Block Diagram2](https://github.com/noxiddd/WirelessHydroponics/blob/master/Hydroponics%20block2.png)

The website is mainly written in html and php.


This is the Main page of the website, user logs in here.(Currently has security issues)


The [index.php](https://github.com/noxiddd/WirelessHydroponics/blob/master/index.php) file has a form which accepts the users input, the check is hard coded and thus is insecure currently.

![Website](https://github.com/noxiddd/WirelessHydroponics/blob/master/Screenshot%20from%202016-08-24%2022-30-04.png)

This page([homepage.php](https://github.com/noxiddd/WirelessHydroponics/blob/master/homepage.php)) allows the user to control various parts of the system, by opening and closing valves, air pump etc.
The code checks for the presence of an Arduino, if not there it prompts the user.
![No Arduino?](https://github.com/noxiddd/WirelessHydroponics/blob/master/Screenshot%20from%202016-08-24%2022-28-07.png)

If arduino found, several form buttons are displayed that allow the user to toggle specific solenoid valves on or off, there is also a pin linked to the air pump. Which can also be toggled.

![Homepage](https://github.com/noxiddd/WirelessHydroponics/blob/master/Screenshot%20from%202016-08-26%2001-08-37.png)

Analog read is used to interact with the sensor and the value is printed to the screen without the page being updated. This is achieved using javascript which interacts with the php code which interacts with the port.

<strong>Methodology<strong>

The intended use is a rapsberry-pi but since a working one is not available, a laptop was used running linux.
A lamp server was installed(<strong>L</strong>inux:<strong>A</strong>pache2:<strong>M</strong>ySQL:<strong>P</strong>HP)

Upon doing this a file index.html was created as the default page, this was modified to index.php to run php code. The homepage.php file uses php to open a port at 9600 baud for the arduino, and send a character to the arduino when a button is pressed, there is [code](https://github.com/noxiddd/WirelessHydroponics/blob/master/web_php_duino.ino) running on the arduino that listens to the port for these characters and toggles a pin depending on the characters.

The data from the sensors is logged into a mysql database using PHP, the data can then be used to generate graphs which are useful for determining trends etc during the use of the systems.


##Note:
-Arduino resets everytime a character is sent, causing unexpected behaviour, to fix this put a ~10uF capacitor(electrolytic or otherwise) from the reset pin to ground, this prevents the arduino from resetting and it will behave as expected.

-to read from serial port in php, use fread, make sure at fopen() you have "r+w" and not just w+ or w or else it wont work

