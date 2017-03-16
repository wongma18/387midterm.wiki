# The Code Explained
This code makes heavy use of the TinyGPSPlus library for Arduino. It would be very difficult to perform most of the functions of this device without it.

The first element of the code is library inclusions and initializations for components and global variables. That part is fairly self explanatory. It makes a readable grid layout for the keypad, establishes a software serial port for the GPS, and makes an object for the LCD display.

The next part is the Arduino setup function. This starts the hardware serial monitor and software serial port for the GPS. It also starts the LCD display.

The loop function is always more interesting. The first thing the loop does is check to see if there is any data from the GPS receiver. While there is, it sends a whole bunch of information the the serial monitor. This is an easy way to debug and check the system if you have a computer of smartphone handy to connect.

Next, the system checks if a key on the keypad is pressed. If the key pressed is '#' or '*', then the mode will be incremented or decremented respectively. The operation modes are as follows:
1. Show that the system is on by writing 'GPS READY' to the LCD.
2. Show the current date and universal time.
3. Show the current coordinates in latitude and longitude of the system.
4. Show the speed and course in meters per second and degrees respectively.
5. Enter target coordinates. This will become functional in a future update.
6. Navigate from current coordinates to target coordinates. This is functional but not useful since new target coordinates cannot yet be entered outside of the code.

The values for all of these functions are pulled from the GPS serial port using methods from the TinyGPSPlus library.

Note that the direction the GPS tells you to turn is not necessarily the smallest rotation. It may be quicker to turn the other direction in some cases. This will also be fixed in the next update.

The code is fairly simple and easily modifiable. If you want to add more functions, simply make new methods and add another case in the existing mode switch.