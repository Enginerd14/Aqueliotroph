<img width="2560" height="1217" alt="2026-12-31 (9)" src="https://github.com/user-attachments/assets/21be0d81-d942-445e-a494-7614be759975" />## 2nd July 2026: Wiring and schematics
I began the project by creating a schematic for all the wiring of the components. I decided to use an arduino uno: I know it's outdated and there are better microcontroller boards but the circuit components for this project are very simple and I already had two availale. I first decided to do this in KiCad however the pin numbering and labelling was confusing me so I switched over to tinker cad as I was using an arduino uno. This made it much easier to create a full schematic. Then I used really basic code to just simply test each component by produing a basic output on the simulation and confirmed the wiring was correct. 

Schematic:

<img width="1588" height="823" alt="image" src="https://github.com/user-attachments/assets/d86090e3-5ab4-4e64-9be5-1a9284c365a5" />

Lapse: https://lapse.hackclub.com/timelapse/tBaE92BHizNh

Time Spent: 00:41

## 2nd July 2026: Building the circuit 
I asssembled the circuit using the arduino uno kit I already had and following my functioning schematic. However after uploading the code to test it, the components did not seem to be working. I could hear a slight clicking sound from the servo but no movement, the motor did not seem to do anything and the LCD was not even turning on so I had no idea whether the LDR was functioning. I double checked the wiring against the schematic and couldn't find an issue. I will troubleshoot each component individually later when I have more time. 

Circuit:

<img width="4032" height="3024" alt="1000019017" src="https://github.com/user-attachments/assets/3d7f4342-e722-4e68-a390-23465f8f1871" />

Lapse: https://lapse.hackclub.com/timelapse/c16ZF1C1VSLh

NOTE: For some reason after 0:06, it stopped taking pictures and is stuck on the same picture, I didn't realise until I finished the circuit. I have a picture of the finished circuit timestamped if that helps

Timestamped photo:

<img width="1883" height="994" alt="image" src="https://github.com/user-attachments/assets/bc760dae-11da-44fe-aeec-33f906c303df" />

Time Spent: 00:36

## 2nd and 3rd July 2026: Designing the model in CAD (Solidworks)
I moved on to creating the design of the product in Solidworks to take a break from circuitry. I based my design of components I already had for a previous project such as 600mm 2020 aluminium extrusion and 6mm pulley belt and pulleys. I created a gantry carraige for the plant to sit on and I plan to attach the pulley belt to this carriage so that as the motor moves, the plant carriage would move too. This will allow it to change positions to optimse sunlight. I then began creating the stands tha would suspend the extrusion in the air. I added in a cut out at the top for the limit switches. Then i moved on to creating a simple rough stand and container to visualise the watering system. I will likely not 3D print this and will use scrap materials around the house for this stand. The idea is I will use the servo to crimp the tube to stop water flowing and then uncrimp it and let gravity take control to water the plant. Once I had made the stand for the water container, I had to edit the stands of the extrusion for the servo. I also filleted the edges to improve overall appearance. 

<img width="967" height="946" alt="image" src="https://github.com/user-attachments/assets/7988cf6c-5bde-45df-8ad2-1b8391de552a" />

2nd July Lapse: https://lapse.hackclub.com/timelapse/DHAjXOzbIMxc     01:42:23

3rd July Lapse: https://lapse.hackclub.com/timelapse/Rks5L6Anx1pu     01:06:49

Time Spent: 02:49

## 4th July 2026: Fixing the circuit
I had a look at the circuit again today and first checked everything against the schematic. As far as I could tell, everything was wired correctly so I tested it again but no change. I then used my other arduino uno to see if I was usign a faulty uno but neither of them worked. So I decided to rewire everything but test it in little bits instead. I began with the LCD and this time I got it to turn on but it didn't diaply anything. After further inspection, it turned out I forgot to wire RW to gnd. Once I did this it functioned perfectly. Then I moved onto the LDR which worked perfectly as expected. Then I moved onto the servo which worked after a little bit of thinking as it turned out the code had the wrong pin for the servo. Then I tried the motor but I couldn't get it to work. I tried to power it all through 12v but that failed to work too. After a lot of testing it turned out there was some conflict between the servo and the motor due to pin 9 so I changed the motor to connect to pin 6 for pwm and then rewired the l293d to the arduino and this time it worked. 

Lapse: https://lapse.hackclub.com/timelapse/w8Zyqny9Opo1     00:05:00

Lapse: https://lapse.hackclub.com/timelapse/GnqO4-OK7IQY     01:17:00

NOTE: It happened again :( after 8 minutes it stopped taking pictures. I have timestamped videos and pictures throughout the time (attached below) but no continuous video.

<img width="1887" height="1000" alt="image" src="https://github.com/user-attachments/assets/24683faf-1409-4955-8603-46c2b4e3988f" />

<img width="857" height="1174" alt="markup_1000019334" src="https://github.com/user-attachments/assets/3134ea07-4f70-429f-8cd8-f9de4b438944" />

<img width="852" height="970" alt="markup_1000019333" src="https://github.com/user-attachments/assets/8f04e9d0-c597-4716-8446-0e981c7e5b89" />

<img width="869" height="972" alt="markup_1000019332" src="https://github.com/user-attachments/assets/0d07799f-a1a0-4c53-bee5-5836965f8875" />

<img width="1897" height="998" alt="image" src="https://github.com/user-attachments/assets/1bab59d5-9dcc-4b8c-b715-1a51ba20feba" />

<img width="1891" height="997" alt="image" src="https://github.com/user-attachments/assets/1c665162-1e5b-4e1a-8165-100169b87412" />

I spent another half an hour at night that I didn't bother to use lapse for becuase it wasn't working so I have included a timestamped photo below.

<img width="854" height="1188" alt="markup_1000019342" src="https://github.com/user-attachments/assets/8e091b8f-6fe6-4b1b-9160-dc2e8b8444ac" />

Video of working circuit:

https://youtu.be/JYhf91gpHcE

Time Spent: 01:52

## 5th July 2026: Designing the PCB
I designed my PCB so that it could be like a shield and stack on top of the arduino uno. I used an arduino uno footprint as a template to place everything in the correct place before removing the footprint and adding in pin sockets where they would be on the arduino uno. I then added in all the trace lines to complete the PCB.

<img width="952" height="881" alt="image" src="https://github.com/user-attachments/assets/44ac10e6-feb0-43fe-8fe8-32a3cd7c8000" />

<img width="1100" height="875" alt="image" src="https://github.com/user-attachments/assets/7e98ee64-f4ba-4d33-8afe-41abc57138ef" />

Lapse: https://lapse.hackclub.com/timelapse/jVmM2SpNe8C-

Time Spent: 2:00

## 5th July 2026: Fixing the CAD model
I changed the stand on the right to accomodate the motor and also a PCB and realised that the square hole for the extrusion was too small so resized that. As I was fixing the model, I realised I forgot the V-wheels for the plant pot carriage so will have to redesign that tomorrow :(

<img width="437" height="265" alt="image" src="https://github.com/user-attachments/assets/5861dd04-8386-4b2d-bac4-87881880d554" />

Lapse: https://lapse.hackclub.com/timelapse/tX8e8igjWN-x 

Time Spent: 00:29

## 7th July 2026: Fixing the CAD model
I first added a moisture sensor into the circuit. Then, I had to redesign the entire plant carriage assembly. This means I will have to reassemble the main assembly all over again tomorrow. To add v wheels to the plant carriage I had to spit it into two bodies and will use a 40mm M5 screw to fix the two bodies together adding v wheels inbetween. 

<img width="820" height="499" alt="image" src="https://github.com/user-attachments/assets/7a0281d3-791b-411b-bd1c-f5735f899892" />

<img width="477" height="297" alt="image" src="https://github.com/user-attachments/assets/c27099ea-3b83-48de-9b2c-e8e0b96491d9" />

Lapse: https://lapse.hackclub.com/timelapse/ZRIUK9M7NHi8

Time Spent: 02:06

## 8th July 2026: Adding to circuit and fixing the CAD model
I added another motor to the breadbaord schematic on tinkercad as a placeholder for a DC water pump. I will attempt to avoid buying and having to use the water pump and will attempt my servo method first but I'm keeping the option open. I then increased the height of the stands and fixed the final assembly. 

<img width="1669" height="980" alt="image" src="https://github.com/user-attachments/assets/878217bd-4abd-4a0a-9fa6-7d46a7048a70" />

<img width="1380" height="829" alt="image" src="https://github.com/user-attachments/assets/9b5cb281-7713-4887-9e69-f4c9588de92e" />

Lapse: https://lapse.hackclub.com/timelapse/WA_zX9wjQfdF 

(I added an extra 20mins to the final time becuase I spent some time adding spaces for the nuts for fixing the two halves of the carriage but forgot to record it with Lapse.)

Time Spent: 01:07 

## 9th July 2026: Fixing Kicad Schematic and PCB
I added in the final components to the schematic and realised that the PCB footrpint for the uno was reversed. This meant I had to remake the entire PCB and schematic using a template instead of a footprint. This was harder than using the reversed footrpint as the top row of digital pins were heavily used so it was difficult to add traces that didn't intersect. Eventually I resorted to oversizing the PCB so that I didn't have to use any wires or 0ohm resistors as jumpers. 

<img width="1004" height="590" alt="image" src="https://github.com/user-attachments/assets/0bc3a2c1-c4fe-4807-96e1-0caa17c79df7" />

<img width="1089" height="915" alt="image" src="https://github.com/user-attachments/assets/e1444fca-3fa1-49e0-9b21-61c467bed61c" />

<img width="853" height="600" alt="image" src="https://github.com/user-attachments/assets/2ead55f2-5a0d-4cbe-a4a7-c2330dc323c7" />

Lapse: https://lapse.hackclub.com/timelapse/YqrEKAufjbH9

(Lapse or google or smth crashed halfway through and I didn't realise so I have added 30mins on to final time for the work that was not recorded.)

Time Spent: 01:42 

## 9th July 2026: Adding in limit switches to schematic and PCB
I checked the size of the PCB and found that it was around 55mmx85mm which is well below JLCPCB's limit. Then I checked whether the space in the stand that will be 3D printed is big enough for the PCB and it was perfectly sized. Afterwards, I realised I forgot the limit switches so I went back to the breadboard on tinkercad and added them to pin A2 and A3 as I ran out of digital pins. Then I added in the code to be able to test the switches and found that they worked as expected. Then I added in two 1x03 pin sockets to the PCB for the limit switches to connect to. 

<img width="1674" height="1006" alt="image" src="https://github.com/user-attachments/assets/6cd8bcc3-95f1-469c-98a5-afdc2f55a62b" />

<img width="1304" height="689" alt="image" src="https://github.com/user-attachments/assets/4cdf3e64-cafb-4a7b-a3c2-a1ef2933e8cf" />

<img width="909" height="753" alt="image" src="https://github.com/user-attachments/assets/fef4c669-894b-4a4a-93aa-2d4b48815d3c" />

<img width="1333" height="1112" alt="image" src="https://github.com/user-attachments/assets/c53b3609-0a00-4cbb-a3d6-9b2441dd983e" />

<img width="901" height="876" alt="image" src="https://github.com/user-attachments/assets/b5b898e3-bd8a-4cd6-8de9-1fa979e3bf29" />

Time Spent: 00:47 

## 10th July 2026: Writing the code
I began writing the code for the project using VS code and recording my time spent using hackatime. I wrote the code so that the project functions like this: 

- To track sunlight: the Plant pot carriage will have an LDR and will move to 5 different positions on the aluminium extrusion and will record where light was highest and will move to that position to optimise sunlight
- To water plant: I decided to use the pump method as everything about it is just simpler and more fool proof. This works by just using the soil moisture sensor to detect low moisture levels in soil and trigger pump to release water
- I then added in code to display the details on the LCD

<img width="521" height="1344" alt="image" src="https://github.com/user-attachments/assets/56645502-ff47-4361-b4f6-f90a161829a4" />

Time Spent: 01:43 

## 16th July 2026: Fixing the models
The models I had designed were requiring too much filament and time to print mainly because of the supports due to overhangs. Thus, I decided to redesign  the parts completely. As I am now using the pump instead of the servo to water the plant I reduced the length of the stand and removed the overhang so no need for support there. Then I looked at the plant carriage. I took inspiration from my pen plotter project and completely simplified it so that there were no overhangs. I couldn't really do much on the other stand but there was one overhang that I managed to remove. I then had to recreate the assembly but this time it was much smaller and simpler as I was not using the servo and gravity to water the plant. 

<img width="1487" height="984" alt="image" src="https://github.com/user-attachments/assets/8b0a5004-6456-4572-8ed5-d0dcc7046deb" />

<img width="1493" height="336" alt="image" src="https://github.com/user-attachments/assets/3b046597-4b5b-4570-8dfa-55e3bb96b81f" />

<img width="1512" height="408" alt="image" src="https://github.com/user-attachments/assets/707d6126-6a9a-4bbe-81ef-622924b10aa8" />

Time Spent: 00:45

## 5th August 2026: Responding to review

I removed the servo from my PCB and schematic and updated the BOM. Then I looked into adding a pulley belt into my CAD model to show the movement of the carriage. The idea is that when the motor rotates, it pulls on the pulley belt which is fastened to the plant carriage thus dragging the plant carriage along with it. The last image uses the red pen to show how the belt will attach to the carriage (sorry my CAD skills aren't good enough to add that in the model directly).

<img width="1440" height="875" alt="image" src="https://github.com/user-attachments/assets/04f6f824-de95-4e85-99ac-2755b8caf644" />

<img width="1210" height="752" alt="image" src="https://github.com/user-attachments/assets/8f1cca4b-ac93-4197-9349-bca7d6ad205b" />

<img width="1795" height="1026" alt="image" src="https://github.com/user-attachments/assets/f5edb8af-67b8-460d-9ea5-f463270ef854" />

https://lapse.hackclub.com/timelapse/5MZtIGj5UeVw

Time Spent: 00:22

## 6th August 2026: Responding to review

My computer crashed and didn't save any of the work so I had to redo the belt. Then I modelled a zip tie to show how the motor will be fixed to the 3D printed parts and finished off by adding the PCB mounted on the Arduino UNO R3. I had to add all the CAD files onto github as a zip folder to compress them as github only has a 25mb file limit.

<img width="1385" height="771" alt="image" src="https://github.com/user-attachments/assets/3eb62067-2dea-4f91-b22b-cf8a4dc4c9c6" />

https://lapse.hackclub.com/timelapse/rQG-F8ZIK_1B

Time Spent: 00:42

# BUILD

## Part 1

Began by assembling the frame which involved attaching the 3D printed parts to the aluminium extrusion using m5 bolts and then attaching the v wheels to the gantry carriage and putting it onto the frame so the wheels allow it to slide along the rail. 

https://lapse.hackclub.com/timelapse/MPVT1h-pILlq    Lapse was still broken so I have timestamped photos below

<img width="2560" height="1143" alt="2026-12-31" src="https://github.com/user-attachments/assets/eb152680-6ed7-4976-821f-0db07aeb8c9e" />

<img width="2560" height="1312" alt="2026-12-31 (1)" src="https://github.com/user-attachments/assets/d9dbc8df-e1a0-410c-9815-9a6b9bb665c8" />

Time Spent: 00:18

## Part 2

Started soldering components onto the PCB like the sockets headers and capacitors

https://lapse.hackclub.com/timelapse/Ztux5DTDPGyV   Lapse was still broken so I have timestamped photos below

<img width="2560" height="858" alt="2026-12-31 (2)" src="https://github.com/user-attachments/assets/de81ac3b-b8ea-46d6-8ee2-2daa7d9d314b" />

<img width="2560" height="1235" alt="2026-12-31 (3)" src="https://github.com/user-attachments/assets/c111fb1c-8414-42df-a582-ef19bd9ed6ab" />

Time Spent: 00:36

## Part 3

Soldered more components onto the PCB like the motor, ldr moisture sensor, final limit switch, l293d. Most of these required really long wires to be able to be connected while in position on frame

https://lapse.hackclub.com/timelapse/_aAToKb4OCc5 Lapse was still broken so I have timestamped photos below

<img width="2560" height="981" alt="2026-12-31 (4)" src="https://github.com/user-attachments/assets/fda3c0a8-058f-41a0-b2cb-6d92ba362cc3" />

<img width="2560" height="834" alt="2026-12-31 (5)" src="https://github.com/user-attachments/assets/d42aacfe-174a-498d-8fbc-aa589a942021" />

<img width="2560" height="1008" alt="2026-12-31 (6)" src="https://github.com/user-attachments/assets/b25ba4eb-04f0-4e61-865d-e5a8dc01eb8e" />

<img width="2560" height="723" alt="2026-12-31 (7)" src="https://github.com/user-attachments/assets/8e9e4488-d722-4ee8-9d32-3bba5ca73cd8" />

<img width="2560" height="1217" alt="2026-12-31 (9)" src="https://github.com/user-attachments/assets/9d536279-f6ba-42cc-8f1b-4661934f3628" />

Time Spent: 01:59

## Part 3

Troubleshooted to see why PCB was not working. Checked each component on breadboard to ensure they were all functioning as expected which they were. Then tried reflowing and adding sodler to all the connections to see if a loose connection would be fixed and then retested but still no luck. 

https://lapse.hackclub.com/timelapse/wQlS9qUX01y3

https://lapse.hackclub.com/timelapse/5zWx0O5wKztb (Sorry for weird angle, lapse only works on phone)

<img width="339" height="163" alt="image" src="https://github.com/user-attachments/assets/eb1333d5-0787-4636-ae59-992705a19b32" />

Time Spent: 01:16

## Part 4

As PCB was still not working, I decided to test entire functionality on a breadboard

https://lapse.hackclub.com/timelapse/2P2BqeU3inz_

<img width="355" height="155" alt="image" src="https://github.com/user-attachments/assets/63e734d4-610a-44e0-b7d4-c338c72030a0" />

Time Spent: 01:04

## Part 5

As PCB was still not working, I decided to test entire functionality on a breadboard. Although, after connecting everything up I couldn't get it to work on breadboard either. 

https://lapse.hackclub.com/timelapse/2P2BqeU3inz_

<img width="355" height="155" alt="image" src="https://github.com/user-attachments/assets/63e734d4-610a-44e0-b7d4-c338c72030a0" />

Time Spent: 01:04

## Part 6

I made a couple of changes to the code to make sure my pins matched the code and checked continuity and voltage using a multimeter. It turned out a small section of the breadboard was broken where my l293d was so I used a smaller breadboard and attatced it to the larger one using dupont wires and when I retested it, I got it to work. So I began attaching the electronics to the frame

<img width="1374" height="491" alt="image" src="https://github.com/user-attachments/assets/798f211c-7290-47b2-9957-15d2d6e6077f" />

<img width="1485" height="605" alt="image" src="https://github.com/user-attachments/assets/3cc252bc-1069-42c3-8833-d311275a043c" />

<img width="821" height="530" alt="image" src="https://github.com/user-attachments/assets/06710788-a0d4-497b-b5ce-d49607160456" />

https://lapse.hackclub.com/timelapse/ieyYCbNYsfHT

Time Spent: 02:06

