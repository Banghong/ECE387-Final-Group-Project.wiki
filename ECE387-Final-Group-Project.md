Welcome to the ECE387-Final-Group-Project wiki!

## Introduction
For our final group project, we designed a embedded system that can open the door and turn on the light automatically. We use two LED, one push button, one RF wireless transmitter, one RF wireless receiver, one servomotor and one LCD. For the transmitter part, we use push button as a input and LED as a output. If we push the push button, the transmitter will send the correct radio signal to the receiver and the LED will turn on also. For the receiver part, we use a servo motor instead of the realistic door handle. We simulate the door open by turning the servo motor 90 degrees. The LCD will show “Locked “ all the time expects the receiver received the correct radio signal. If the receiver received the correct radio signal, the LCD will show “Successfully! Unlock”.
 
## Background:
we want to design this embedded system because we think this can make life easier. For the original key, if people lost their key, they need to change the door handle and get a new one. But they don’t need to do that by using this embedded system. They can change the correct radio signal for receiver and use a new transmitter. Also, people can use only one transmitter to control all the doors they need. We used the push button to control the transmitter to send the correct radio signal. If people want to control two different doors, they just need add one push button to the transmitter and use another radio signal. We also think it’s helpful for turning on the light after they open the door. 

## Features for Transmitter&&Receiver
**Receiver module specification:**                                         
Operation voltage: DC5V                                                                                                                                     
Static Current: 4MA                                            
Receiver frequency: 433.92MHZ; 315 Mhz                                            
Sensitivity：－105DB                                            
Dimension：30*14*7mm                                            
External Antenna：32CM signal wire，spiral                                            

**Transmitter Module Specification:**                                     
Operating voltage :3-12V                                            
Operating frequency: 433.92MHz; 315Mhz                                            
Standby current: 0mA                                            
Operating current :20-28mA                                            
Transmission distance:> 500m (open to receiving plate sensitivity at-103dBm distance of more than)                                            
Output Power: 16dBm (40mW)                                            
Transfer rate: <10Kbps                                            
Modulation mode: OOK (Amplitude Modulation)                                            
Operating Temperature: -10 ℃ ~ +70 ℃                                            
Size: 19 × 19 × 8mm

## Circuit Setup
**Transmitter Part**
![](http://a1.qpic.cn/psb?/V10WyXns3cMbV7/d*VGkearVgwE81Utsp6RU8Bh*WgkNX75Vv2gZBczwuU!/b/dHEBAAAAAAAA&bo=VQOAAgAAAAAFB*A!&rf=viewer_4)

**Receiver Part**
![](http://a2.qpic.cn/psb?/V10WyXns3cMbV7/kHYAV2v*J81dTB6moHFTTykVMwOs7W*qyf5oZN25iFI!/b/dAwBAAAAAAAA&bo=VQOAAgAAAAAFB*A!&rf=viewer_4)


## References/Citations

https://github.com/nabontra/ServoTimer2

https://sites.google.com/site/summerfuelrobots/arduino-sensor-tutorials/rf-wireless-transmitter-receiver-module-433mhz-for-arduino

https://www.youtube.com/watch?v=cplAjvAAEDw

https://www.pjrc.com/teensy/td_libs_VirtualWire.html