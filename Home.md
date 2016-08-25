Welcome to the WirelessHydroponics wiki!

The Aim is to create a hydroponics system, autonomous but controllable from from a web and/or app interface, information about the state of the Hydroponics systems is delivered to the user in real-time, and they have the ability to effect changes to the system in real-time.

The website is mainly written in html and php.


This is the Main page of the website, user logs in here.(Currently has security issues)


The [index.php](https://github.com/noxiddd/WirelessHydroponics/blob/master/index.php) file has a form which accepts the users input, the check is hard coded and thus is insecure currently.

![Website](https://github.com/noxiddd/WirelessHydroponics/blob/master/Screenshot%20from%202016-08-24%2022-30-04.png)

This page allows the user to control various parts of the system, by opening and closing valves, air pump etc.
The code checks for the presence of an Arduino, if not there it prompts the user.
![No Arduino?](https://github.com/noxiddd/WirelessHydroponics/blob/master/Screenshot%20from%202016-08-24%2022-28-07.png)

If arduino found, several form buttons are displayed that allow the user to toggle specific solenoid valves on or off, there is also a pin linked to the air pump. Which can also be toggled.

![Homepage](https://github.com/noxiddd/WirelessHydroponics/blob/master/Screenshot%20from%202016-08-24%2022-29-58.png)

There are issues reading from the arduino.

<strong>Methodology<strong>

The intended use is a rapsberry-pi but since a working one is not available, a laptop was used running linux.
A lamp server was installed(<strong>L</strong>inux:<strong>A</strong>pache2:<strong>M</strong>ySQL:<strong>P</strong>HP)

