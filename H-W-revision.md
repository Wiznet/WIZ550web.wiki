##  H/W Revision 1.2 #
 - Modified silk of switch operation information
        - SW3(boot)
        - SW4(app_boot)
 - Modified PCB inner layer
        - VCC and GND of the inner layer were connected to CHGND.
        - It separate to CHGND

##  H/W Revision 1.1 #

 - Add Resistor 33R Damping for EMI issue
 	- Ethernet TX/RX Signal 
 - Changed MCU
 	- STM32F103RBT6(128KB Flash, 20KB SRAM) -> STM32F103RCT6(256KB Flash, 48KB SRAM)
 - Add Boot SW(Slide SW) 
 - Add App_Boot SW (Slide SW)
 	- App_boot SW is H/W Trigger pin
 	- This pin H/W Rev1.0 is D8, H/W rev1.1 is using App_boot Slide SW.
 - Add SWD pin(JTAG) - 1.27pitch 10pin
 - Add EEPROM(24AA64I-T/OT)
 	- Connect to I2C Peripheral pin
 		- Rev 1.0
			- PB06 - D13
			- PB07 - D14
		- Rev 1.1
			- PB06 - I2C_SCL
			- PB07 - I2C_SDA
 - Artwork
 	- Renewal Artwork
 	- changed screw hole pixed open (protect EMI)
 - Changed possible Cortex-M4 pin to pin matching
 - Add Test point (3V3D, GND)
 - Changed GPIO pin list (Digital & SPI CS pin) 
	 - Rev 1.0
		 - D0 - PC06
		 - D1 - PC07
		 - D2 - PC08
		 - D3 - PC09
		 - D4 - PA08
		 - D8 - PC12
		 - D13 - PB06
		 - D14 - PB07
		 - Flash memory CS (External memory) - PB11
		 - Debug LED 0 - PC04 
		 - Debug LED 1 - PC05
	 - Rev 1.1
	 	 - D0 - PC00
		 - D1 - PC01
		 - D2 - PC02
		 - D3 - PC03
		 - D4 - PC04
		 - D8 - PC05
		 - D13 - PC06
		 - D14 - PC07
		 - Flash memory CS (External memory) - PB09
		 - Debug LED 0 - PA08 
		 - Debug LED 1 - PC12
		 - I2C_EEPROM_SCL - PB06
		 - I2C_EEPROM_SDA - PB07


## F/W Modify list by H/W revision v1.1 ##

 - Changed MCU Memory size
 	- ldscripts -> mem.ld Memory Size change
 	- RAM, FLASH size change
 	- BOOT is 24KB -> 28KB
 	- APP is 97KB -> 222KB
 - Changed GPIO pin (H/W Rev 1.1 Pinout list 확인)
 - Changed App_Boot pin code
 	- This pin H/W Rev1.0 is D8, H/W rev1.1 is using App_boot Slide SW.
 - Changed Flash memory CS pin
 	- PB11 -> PB09
 - Add EEPROM code
 	- H/W Rev1.0 is Serial flash memory operation.
 	- But, H/W Rev1.1 is EEPROM operation. So, TFTP and operation code is using EEPROM
 - Changed TFTP code
 	- It is changed EEPROM operation.