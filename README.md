# DIY RC car
-------------

A **1/10 scale DIY RC car** designed for on-road and a bit worse mud roads, not off-road. Planned for 80-100km/h max speed, although I'm not sure what is going to be it's max speed when built.

I made this as I'm a car enthusiast and wanted to make my own RC car and see how it'll look like and work.

For that I made plenty of things, but first see the BOM to understand the explanation of the project easier later:

## FULL BOM:
 
  ### Controller
   1. **Breadboard** for controller
   2. **2 pcs 18650** Li ion cell
   3. **18650 cell holder** - already have
   4. 1pcs **BEC 5V**
   5. **ESP32S3** dev board
   6. **2 pcs joystick** - already have

  ### RC Car
   7. **Battery** 4S 3700mAh LiPo for poering the car - already have
   6. **Servo** Dfrobot SER0063
   7. **BLDC motor** Ysido 3660 1750kV 
   8. **ESC** High + Low current side
   9. **2pcs BEC** one with 5V for MCUs, the other 6V output for servo
   10. **Nucleo** dev board with **STM32G474RE**
   11. **ESP32S3** dev board
 
 ### Controller:
  An **ESP32S3 dev board with two joysticks** powered with BEC from **2S Li-ion** battery. It would communicate with the on-board ESP32 with ESP32-NOW 
  **I thought of the controller side just as wired stuff on a breadboard no DIY housing or such** 
  
  An other option would be to host a **local webserver on the ESP32** installed on the car and connect to it **with mobile**. I have a firmware fo the joystick solution, but it's just theoretical, havn't tried it. It's rather a guideline or sketch

 ### On-board MCUs:
  1. **ESP32S3 dev board** to handle the servo and forward the received throttle value from controller to the STM32 with SPI
  
  2. **Nucleo dev board** with **STM32G474RE** chip to handle BLDC driver chip. It'd use SimpleFOC library and current sense

Open images folder for all the screenshots, images. For cleaner look I pasted just one-one screenshot.
------------------------------------------------------------------------

# The project is to build a RC car described above, for that I made:

  1.  ### Main frame:
        Modelled in **Fusion360**, it holds the electronics, steering, differential, moreover gives the possibility to fix a car body in the future (also tried to modell the whole car body, but I didn't have the skills, patience and time)
In the image the differential has just part of it's housing and just front wheels, to modell the needed space for steering.These lacks are to reduce my computers burdens, sorry, but full, detailed pictures are at the differential & steering section
<img width="1181" height="482" alt="kép" src="https://github.com/user-attachments/assets/5c974fb8-9e96-4a69-8e24-edd3e35af1b0" />


  3. ### Differential:
        A **fully custom, theoretically working** (I havn't tested it in reality so don't know) differential. It's **equipped with bearings, gears from JLCMC**, but I thought I'd have the **whole 3D printed first as a prototype** to see where it meets the biggest wear, strain or if the whole concept would work. **Just after that would I purchase gears where I see the need**.

<img width="751" height="433" alt="kép" src="https://github.com/user-attachments/assets/110b79aa-1d7f-4f7f-8e75-b35b3d52f57f" />


  4. ### Steering:
        Also **self-made steering** that can drive the front wheels and steer them with the connected **servo**. **Beacause of the lack of documentation**, I will **screw the servo's arm to a 3mm 3D printed wheel** to connect them. I know it's not the best, but without the servo and its arm I **couldn't find dimensions** concerning that, just where are the holes on the servo.


     <img width="1280" height="604" alt="kép" src="https://github.com/user-attachments/assets/6e055137-6d07-4061-9589-d52ecc525522" />


  6. ### ESC
        The ESC is divided to 2 PCBs in order to lower manufacturing costs, can be conneced with soldering the high current side's pins to the low current side. **For detailed guide visit the PCB folder**:

     1.  **High current side**: containing the 6 MOSFET, shunt resistors, power & ground pads, huge copper areas, via stitches a real electrical beast. Planned for **50A peak bursts, around 30A continous** strain. It should be manufactured with **2 oz copper**.

        <img width="594" height="717" alt="kép" src="https://github.com/user-attachments/assets/9817cd9f-d87d-461a-96fe-1407ffa6909f" />   <img width="1206" height="717" alt="kép" src="https://github.com/user-attachments/assets/8b25965d-898a-45f7-b205-1d4c40026dfe" /> 

     3. **Low current side**: based on TI's **DRV8305** chip, made with the official documentation. Pads as outgoing for all pins, labeled as in the documentation
    
  <img width="1180" height="595" alt="kép" src="https://github.com/user-attachments/assets/9ec5bf12-2c6a-4a3e-80cc-dca2935b8488" />
  <img width="1331" height="738" alt="kép" src="https://github.com/user-attachments/assets/258401b6-de06-4b21-8f2d-21b96cb7e02e" />

  8. ### BEC
      Buck converter with 90+ % efficiency that can convert maximum 28V to 5 or 6V voltage. Based on TI's TPS543021DRLR chip with 10mm wide traces should handle continous 3A current. The received voltage should be always higher than the outgoing voltage **For detailed guide and figures visit the PCB folder**

     <img width="819" height="495" alt="kép" src="https://github.com/user-attachments/assets/88d822a5-d92e-4dd1-960e-3fb2153362ae" />

     <img width="1109" height="523" alt="kép" src="https://github.com/user-attachments/assets/59e0f8e4-612d-43ff-b8dd-6385b3e58828" />

  9. ### Firmwares:
      **Made firmwares to controller ESP32, on-board ESP32, Nucleo dev board** with STM32G474RE chip, but **havn't tried it**. They are **based on examples, tutorials** found online, also **used AI** to help when I struggled with the STM32 and ESP32 connection on the car with SPI. Used **ESP32-NOW library for wireless communication**, **SimpleFOC library for controlling DRV8305** chip

 
 

    
         


