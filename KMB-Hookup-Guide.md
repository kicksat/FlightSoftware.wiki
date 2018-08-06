**Flashing the Bootloader**

Set up JLink pins as shown in the photos.

![](FlightSoftware/KickSat-2/libraries/Tutorial Images/flash1.PNG)

![](FlightSoftware/KickSat-2/libraries/Tutorial Images/flash2.PNG)

Power with micro usb and then plug in JLink. Open Atmel Studio.

Select the Device Programming Button. 

![](FlightSoftware/KickSat-2/libraries/Tutorial Images/flash3.PNG)

A pop up should appear. Select the J-Link tool, the ATSAMD21G18A Device and the SWD interface.

Click Apply.

![](FlightSoftware/KickSat-2/libraries/Tutorial Images/flash4.PNG)

Next select read.

![](FlightSoftware/KickSat-2/libraries/Tutorial Images/flash5.PNG)

After a few seconds it should recognize the device signature and target voltage (3.3v). If not, check that everything is connected properly and the board is powered.

Select Memories from the toolbar on the left. 

![](FlightSoftware/KickSat-2/libraries/Tutorial Images/flash6.PNG)

Copy the path for the bootloader code into the flash field. This can be any bootloader code but we have been using the Sparkfun bootloader located in the bootloaders folder of the github.

C:\Users\<username>\Documents\GitHub\FlightSoftware\KickSat-2\bootloader\SparkfunBootloader.h

![](FlightSoftware/KickSat-2/libraries/Tutorial Images/flash7.PNG)

Select Erase Flash before programming

![](FlightSoftware/KickSat-2/libraries/Tutorial Images/flash8.PNG)

Select Program and your bootloader will be flashed!!!

![](FlightSoftware/KickSat-2/libraries/Tutorial Images/flash9.PNG)

Note: Make sure you never set the security bit by accident. This will totally lock the micro and you will not be able to flash anything.

![](FlightSoftware/KickSat-2/libraries/Tutorial Images/flash10.PNG)



