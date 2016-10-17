Dragonfly has four readily accessible I2C ports: I2C0 on the back pads, I2C0 on pins 20 & 21 (marked SDA/SCL in silkscreen on the board top), I2C1 on pins A4 & A5 (traditional Arduino I2C) and I2C2 on pins 3 & 4 (see the Dragonfly pinout map on the home page). I2C0 is the same port and the user can choose to use either the back pads or pins 20 & 21 but not both. But the user can also choose to use I2C0, I2C1, and I2C2 simultaneously. The way these choices are made is with the Wire.begin function invoked usually in the setup function of the Arduino IDE sketch.

         Wire.begin(TWI_PINS_42_43); // set I2C for back pins, the other choice is TWI_PINS_20_21 
         Wire.setClock(400000); //I2C frequency at 400 kHz

         or 

         Wire1.begin();  // Use pins A4 and A5 for I2C
         Wire1.setClock(400000); //I2C frequency at 400 kHz

         or

         Wire2.begin();  // Use pins 3 and 4 for I2C
         Wire2.setClock(400000); //I2C frequency at 400 kHz

The 400000 is the I2C bus speed (400 kHz), and the user can choose 100000, 400000, or 1000000, _etc_ if the I2C sensors support these rates.

Just make sure you use these simple read/write functions to do your I2C transactions:

	       // I2C read/write functions  

	        void writeByte(uint8_t address, uint8_t subAddress, uint8_t data) {
	        uint8_t temp[2];
	        temp[0] = subAddress;
	        temp[1] = data;
	        Wire.transfer(address, &temp[0], 2, NULL, 0); 
	        }

	        uint8_t readByte(uint8_t address, uint8_t subAddress) {
	        uint8_t temp[1];
	        Wire.transfer(address, &subAddress, 1, &temp[0], 1);
	        return temp[0];
	        }

	        void readBytes(uint8_t address, uint8_t subAddress, uint8_t count, uint8_t * dest) {
	        Wire.transfer(address, &subAddress, 1, dest, count); 
	        }

These will work for I2C0 when using Wire. For I2C1 the Wire must be changed to Wire1 everywhere, and for Wire2  the Wire calls must be changed to Wire2, etc. This is similar to the i2c_t3.h I2C library commonly used for the Teensy 3.X and should be straightforward and easy for the user to implement.

	 

