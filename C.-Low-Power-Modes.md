Dragonfly has a variety of low power modes, many of which are exposed in the current Arduino core. Full power mode (Range 1) can be chosen by specifying CPU clock speeds from 32 MHz to 80 MHz in the Arduino IDE. Medium power mode (Range 2) is accessed by choosing CPU speeds of 16 or 24 MHz, and low power mode (LPRun) is accessed by choosing CPU clock speeds between 1 and 8 MHz. 

The USB controller requires a clock speed of at least 16 MHz so if the STM32L4 detects the USB cable is connected on power up or reset it will run the CPI clock at 16 MHz. If you want lower power modes, just flash the program with the appropriate clock speed and when the Dragonfly is reset (or powered on) without the USB cable connected it will run at the selected clock speed.

The three different ranges of power allow the user to select the appropriate trade off between performance and power efficiency. A simple demonstration can be seen below where  the current usage in milliAmps as a function of CPU clock speed in MHz is plotted for the Dragonfly running a simple led blink program which flashes an led at a one second interval as well as writes the STM32L4 chip temperature and board VCC voltage to serial output. While this is not a particularly useful program, it serves well to illustrate the current usage as a function of power mode and clock speed.

![blink](https://cloud.githubusercontent.com/assets/6698410/19427190/424d6a1a-93f7-11e6-854d-fcc3dd914c2d.jpg)

You can see that the current used drops linearly with reductions in CPU clock speed and there are discontinuities as the lower power modes are entered. The user can choose to run continuously in a low power mode to reduce average power consumed. Note that running at a still respectable 24 MHz uses 40% of the current as running at the full power 80 MHz; running at 8 MHz drops the current usage by another factor of two. 

Better still is to be able to transition dynamically between power modes depending on the demands on the processor. Some of this is already done dynamically in order to drop the average power usage at all clock speeds while waiting for interrupts or waiting for events, etc. Soon the user will be able to chose to enter various low power modes for a specific time or while waiting for a specific event (sensor interrupt, etc) for fuller control over the average power usage.

It should be clear that running at low power (~1 MHz) most of the time and ramping up the power to respond to a sensor data ready interrupt, threshold event detection, or to log some data into the flash memory before returning to the low power state could keep the average power usage well under 1 mA. This is a necessary strategy for long-lived battery-powered applications; a 500 mAH LiPo battery at ~1 mA average power usage means twenty days before recharging. Or continuous recharging via a [small solar cell](https://www.oshpark.com/shared_projects/tksisJZ6) becomes feasible.

By using the very lowest power options (STANDBY and STOP), the average power used during processor idle drops significantly further. Here is a complete example of how to use the STOP mode with a timeout (STM32.stop(timeout);) in the main loop to periodically read sensors, output the data to the display (serial output doesn't work once STOP mode is entered), and then go back to sleep for a particular time (in this case, five seconds):

    void loop()
    {
    // BME280 Data
    rawTemp =   readBME280Temperature();
    temperature_C = (float) BME280_compensate_T(rawTemp)/100.0f; // temperature in Centigrade
    temperature_F = 9.0f*temperature_C/5.0f + 32.0f;
    rawPress =  readBME280Pressure();
    pressure = (float) BME280_compensate_P(rawPress)/25600.0f; // Pressure in millibar
    altitude = 145366.45f*(1.0f - powf((pressure/1013.25f), 0.190284f));
    rawHumidity =  readBME280Humidity();
    humidity = (float) BME280_compensate_H(rawHumidity)/1024.0f; // Humidity in %RH

    // VEML6040 Data
    getRGBWdata(RGBWData);
    redLight = (float)RGBWData[0]/96.0f;
    greenLight = (float)RGBWData[1]/74.0f;
    blueLight = (float)RGBWData[2]/56.0f;
    ambientLight = (float)RGBWData[1]*GSensitivity;

    rawPress =  readBME280Pressure();
    pressure = (float) BME280_compensate_P(rawPress)/25600.0f; // Pressure in mbar
    rawTemp =   readBME280Temperature();
    temperature_C = (float) BME280_compensate_T(rawTemp)/100.0f;
    rawHumidity =   readBME280Humidity();
    humidity = (float) BME280_compensate_H(rawHumidity)/1024.0f;
 
      Serial.println("BME280:");
      Serial.print("Altimeter temperature = "); 
      Serial.print( temperature_C, 2); 
      Serial.println(" C"); // temperature in degrees Celsius
      Serial.print("Altimeter temperature = "); 
      Serial.print(9.0f*temperature_C/5.0f + 32.0f, 2); 
      Serial.println(" F"); // temperature in degrees Fahrenheit
      Serial.print("Altimeter pressure = "); 
      Serial.print(pressure, 2);  
      Serial.println(" mbar");// pressure in millibar
      altitude = 145366.45f*(1.0f - powf((pressure/1013.25f), 0.190284f));
      Serial.print("Altitude = "); 
      Serial.print(altitude, 2); 
      Serial.println(" feet");
      Serial.print("Altimeter humidity = "); 
      Serial.print(humidity, 1);  
      Serial.println(" %RH");// pressure in millibar
      Serial.println(" ");

      getRGBWdata(RGBWData);
      Serial.print("Red raw counts = ");   Serial.println(RGBWData[0]);
      Serial.print("Green raw counts = "); Serial.println(RGBWData[1]);
      Serial.print("Blue raw counts = ");  Serial.println(RGBWData[2]);
      Serial.print("White raw counts = "); Serial.println(RGBWData[3]);
      Serial.print("Inferred IR raw counts = "); Serial.println(RGBWData[3] - RGBWData[0] - RGBWData[1] - RGBWData[2]);
      Serial.println("  ");
 
      Serial.print("Red   light power density = "); Serial.print((float)RGBWData[0]/96.0f, 2); Serial.println(" microWatt/cm^2");
      Serial.print("Green light power density = "); Serial.print((float)RGBWData[1]/74.0f, 2); Serial.println(" microWatt/cm^2");
      Serial.print("Blue  light power density = "); Serial.print((float)RGBWData[2]/56.0f, 2); Serial.println(" microWatt/cm^2");
      Serial.println("  ");

      Serial.print("Ambient light intensity = "); Serial.print((float)RGBWData[1]*GSensitivity, 2); Serial.println(" lux");
      Serial.println("  ");

      // Empirical estimation of the correlated color temperature CCT:
      see https://www.vishay.com/docs/84331/designingveml6040.pdf
      float temp = ( (float) (RGBWData[0] - RGBWData[2])/(float) RGBWData[1] );
      float CCT = 4278.6f*pow(temp, -1.2455f) + 0.5f;

      Serial.print("Correlated Color Temperature = "); Serial.print(CCT); Serial.println(" Kelvin");
      Serial.println("  ");

      display.clearDisplay();
      display.setCursor(0,0); display.print("P "); display.print(pressure); display.print(" mbar");
      display.setCursor(0,10); display.print("Alt "); display.print(altitude, 1); display.println(" ft");
      display.setCursor(0,20); display.print("T "); display.print(temperature_C, 1); display.print(" C ");    display.print(9.0f*(temperature_C)/5.0f + 32.0f, 1); display.println(" F");
      display.setCursor(0,30); display.print("rH "); display.print(humidity); display.print(" %rH");
      display.setCursor(0,40); display.print("R "); display.print((float)RGBWData[0]/96.0f); display.print(" mW/cm2");
      display.setCursor(0,50); display.print("G "); display.print((float)RGBWData[1]/74.0f); display.print(" mW/cm2 ");  
      display.setCursor(0,60); display.print("B "); display.print((float)RGBWData[2]/56.0f); display.print(" mW/cm2");
      display.setCursor(0,70); display.print(RTC.getMonth()); display.print("/"); display.print(RTC.getDay()); display.print("/"); display.print(RTC.getYear());     
      Minutes = RTC.getMinutes();
      Hours   = RTC.getHours();     
      display.setCursor(0,80); 
      if(Hours < 10) {display.print("0"); display.print(Hours);} else display.print(Hours);
      display.print(":"); 
      if(Minutes < 10) {display.print("0"); display.print(Minutes);} else display.print(Minutes); 
      display.print(":"); display.print(RTC.getSeconds());  
      display.refresh();
      
      digitalWrite(myLed, HIGH); // flash the led
      delay(1); // 1 ms flash is enough to see
      digitalWrite(myLed, LOW);
      count = millis();

      STM32.stop(5000);    
      }

Witht a 2 second time out, the STM32L432 plus BME280 pressure, humidity, temperature sensor plus VEML6040 RGBW ambient light sensor plus Sharp memory display can run for 120 hours on a 150 mAH LiPo battery, or ~1.25 mA average power usage. At five second timeout I expect the current usage to drop well below 1 mA. Tests are running now...
