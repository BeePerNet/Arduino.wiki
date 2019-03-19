The solution that I am using to communicate with my GPS using an arduino

1. Clean the sketch of the arduino to be able to communicate directly with the UART  
   [https://github.com/BeePerNet/Arduino/tree/master/Empty](https://github.com/BeePerNet/Arduino/tree/master/Empty)

2. Connect the GPS with the arduino

   1. Connect the TX of the GPS to the TX of the arduino. Using only 3.3V of the GPS in the 5V pin is working. The threshold of the arduino is below 3.3V.

   2. Connect the RX of the GPS with the RX of the Arduino (Check if you have to use a voltage divider)  
      [See: how to convert UART voltage from 5v to 3.3v](https://electronics.stackexchange.com/questions/186168/how-to-convert-uart-voltage-from-5v-to-3-3v)

   3. Connect the ground of the GPS with the ground the Arduino.

   4. Connect the VCC pin of the GPS to the 3.3V pin of the Arduino or any external 3.3V regulated provider. The GPS could draw 80mA and the Arduino provide 150mA on the 3.3V pins.

   5. Connect the reset pin to ground to disable the Arduino chip. (Optional) With this, you do not need any sketch.

   This is what I use for an Arduino with CH340C and a Venus GPS Logger of SparkFun (GPS-10920)

      ![GPS Connect_schéma](https://user-images.githubusercontent.com/46988275/54585619-f43b0c80-49f0-11e9-8d16-e31befca4394.png)
      ![GPS Connect_bb](https://user-images.githubusercontent.com/46988275/54585620-f43b0c80-49f0-11e9-9903-d899c4a2d371.png)
		
3. Drivers

   * Use Arduino drivers as usual
   * For Nano using a CH340C chip, [the drivers is there](http://www.wch.cn/downloads/file/65.html)

4. Software

   Use the software provided with your GPD or any NMEA Serial compatible software

   * [For Sparkfun GPS](http://cdn.sparkfun.com/datasheets/Sensors/GPS/GPS%20Viewer%20-%20Customer%20Release.exe).
   * [VisualGPSView](http://www.visualgps.net/#visualgpsview-content).
   * Any serial software like Putty, you will get NMEA strings.

