When you get your Dragonfly it should be enclosed in a mylar bag fresh from the production fab. Open it up and marvel at its beauty and aesthetically pleasing design...but you want to get it working, so this page will walk you through the steps necessary to start using the awesome power of Dragonfly!

The following is for a Windows pc, but the basic steps should be more or less that same for any system.

First, plug a MicroB USB cable into your computer and the other end into the Dragonfly. The green power-on light should come on but nothing much else should happen.

Next, hold down the boot button and press reset, then let the boot button go. Your computer should detect the STM Bootloader embedded in the STM32L476 chip on the Dragonfly. If you look in your Windows Device Manager you should see under Universal Serial Bus controllers an entry for STM Device in DFU Mode. Good, this means your pc has recognized new hardware and the STM Bootloader in particular. We want the pc to view this as other devices too, like a removable hard disk to access the 16 MByte QSPI flash on the Dragonfly, a virtual COM port so you can flash programs on the Dragonfly with the Arduino IDE, etc. So what to do next?

_The current Arduino core is undergoing a lot of changes and if you simply download the core from this repository (https://github.com/GrumpyOldPizza/arduino-STM32L4), put it into a folder at /Arduino/hardware/grumpyoldpizza/STM32L4 and restart your Arduino IDE, you should be able to skip the steps below with the Zadig utility._


Download a friendly USB driver utility called [Zadig](http://zadig.akeo.ie/). This will allow a proper driver for your windows version and enable all of the devices hidden in your new Dragonfly.

Once downloaded, start up Zadig. In the options tab check "List all devices". You should see STM Device in DFU Mode in the Zadig device bar just like it was listed in the Windows Device Manager. Good!

Click replace driver....wait for the "driver was installed successfully" indication. Now your Dragonfly shows up as an STM Device in DFU Mode under the USB devices category. Almost there.

Now, open the Arduino IDE. Make sure to be running Arduino 1.6.8 or later and that you have added "https://grumpyoldpizza.github.io/arduino-STM32L4/package_STM32L4_boards_index.json" to the Additional Boards Manager URLs in the File/Preferences/Settings page of your Arduino IDE. If you are doing this for the first time you might have to close the IDE and restart to have the new preferences take effect. When you restart the IDE you will have to go to the boards manager under Tools then Boards and install STMicroelectronics STM32L4 Boards. Once you have this done, close the board manager and return to Tools/Board and scroll down to find Dragonfly. Choose Dragonfly and return to tools and you should see Dragonfly as the Board, and CPU Frequency at 80 MHz (default) with a range of slower choices, and a port likely just COM 3, the pc system COM port. There will not be a Dragonfly COM port set just yet.

_The current Arduino core is undergoing a lot of changes and if you simply download the core from this repository (https://github.com/GrumpyOldPizza/arduino-STM32L4), put it into a folder at /Arduino/hardware/grumpyoldpizza/STM32L4 and restart your Arduino IDE, you should be able to skip the steps above with the Zadig utility._

Now if you have gotten this far, download the Dragonfly blink sketch from this github repository, copy it into your Arduino IDE and, assuming the Dragonfly is still in the original boot mode you started with, you should be able to simply compile and upload the blink program and then... stand back!

The sketch should load without a COM port in the DFU mode. The rgb led will start blinking red and green as the internal programming completes. Please do not disconnect the Dragonfly during this process. Also, Windows will now start to recognize all of the different types of devices Dragonfly emulates and you should see these devices pop up in your device manager. Windows will assign a COM port to Dragonfly and eventually a removable disk folder will pop up on your screen; this is the 16 MByte QSPI flash memory on board the Dragonfly ready for drag and drop use. Lastly, the rgb led should start blinking red, green, and blue according to the blink program, this means your Dragonfly is ready for your use. You may flash any program now using the Arduino IDE in the usual way and choose the assigned COM port for Dragonfly as the target device.

Good luck with your new Dragonfly, and have fun!

