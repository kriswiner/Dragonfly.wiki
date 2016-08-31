Dragonfly has


Wire.begin(0, 400000, false); means pins 20/21 (marked SDA/SCL on the board top)

	Wire.begin(0, 400000, true); means back pads top)

	Wire1.begin(0, 400000, true); means pins A4/A5

	Wire2.begin(0, 400000, true); means pins 2/3

	 

	And for Wire2 for example, do I need to change all of these:

	 

	// I2C read/write functions for the MPU9250 sensors

	 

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

