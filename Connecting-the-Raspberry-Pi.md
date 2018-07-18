The Raspberry Pi connects to the Lawler bike computer mount. The existing magnet and switch are retained and are used to generate a signal into pin GPIO2 which is pin 3 on the 40 pin header (or 26 pin header on the old RPi). GPIO2 is pulled to +3.3V on header pin 1 via a resistor. A value of the order of 1kohm is adequate. When the flywheel magnet closes the switch in the pick-up, GPIO2 is momentarily connected to 0V (GND). The resistor prevents a direct short circuit of 3V3 to GND which would kill the Raspberry Pi's power.

The following images show a possible cheap connection solution.

![](http://logicmonkey.co.uk/images/IMG_3232.JPG)
![](http://logicmonkey.co.uk/images/IMG_3233.JPG)
![](http://logicmonkey.co.uk/images/IMG_3234.JPG)
![](http://logicmonkey.co.uk/images/IMG_3235.JPG)
![](http://logicmonkey.co.uk/images/IMG_3236.JPG)
![](http://logicmonkey.co.uk/images/IMG_3237.JPG)
![](http://logicmonkey.co.uk/images/IMG_3238.JPG)
![](http://logicmonkey.co.uk/images/IMG_3239.JPG)
![](http://logicmonkey.co.uk/images/IMG_3240.JPG)
![](http://logicmonkey.co.uk/images/IMG_3241.JPG)
![](http://logicmonkey.co.uk/images/IMG_3242.JPG)