# IN THIS FOLDER YOU CAN FIND DOCS OF THE PCBs


They were designed in EasyEDA. The boards are: 
  1. **ESC-low current side** with the IC and its "belongings" and the pins that will fit to the high current side's holes and will be connected with soldering. It's planned to use SimpleFOC library. It features:
     1. TI's DRV8305 chip
     2. Pads as outgoing connecting possibilities for MCU, check the official doc for details, it's labeled as it's in the documentation
     4. Pins to connect with high side as the following:
       <img width="1685" height="1052" alt="kép" src="https://github.com/user-attachments/assets/82ad4d67-cdad-4d09-8d11-48ad810d0d9e" />


  3. **ESC-high current side** with the MOSFETs and shunt resistor and every staff that will meet with the high current and couldn't be placed on low current side. It features
     1. Planned to withstand **50A peak but 30A const** because of traces and copper areas and pads
     2. The MOSFETs have a 120A maximum current
     3. The shunt resistors should be matched with the right gain value with the IC
  5. **BEC** - based on TI's TPS543021DRLR IC. It's planned for **3A const current**. Input voltage has to be higher than the output voltage and maximum 28V.
  That converts the batterys nominal 14.8V (IRL from 14V to 16.6V) to 5 or 6V whether which resistor was soldered to the feedback's voltage divider. Because of that solder:
     
      1. the pad next to R2 to the bigger pad next to it for 5V
      2. the pad next to R3 to the bigger pad next to it for 6V
     <img width="816" height="707" alt="kép" src="https://github.com/user-attachments/assets/54a2da5a-8202-4d2d-a9ef-bf100e9e989c" />

  
