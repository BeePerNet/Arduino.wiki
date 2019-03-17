The solution that I am using to communicate with my GPS using an arduino

1. Clean the sketch of the arduino to be able to communicate directly with the UART

   [https://github.com/BeePerNet/Arduino/tree/master/Empty](https://github.com/BeePerNet/Arduino/tree/master/Empty)

2. Connect the GPS with the arduino

   1. Connect the TX of the GPS to the RX of the arduino. Using only 3.3V of the GPS in the 5V pin is working. The threshold of the arduino is below 3.3V.

   2. Connect the RX of the GPS with the TX (Check of you have to use a voltage divider)
      [See: how to convert UART voltage from 5v to 3.3v](https://electronics.stackexchange.com/questions/186168/how-to-convert-uart-voltage-from-5v-to-3-3v)
		
3. Drivers
4. Software

