# A3 – [Parametric and FEA] 

## Objective
* In this assignment I designed a bar using parametric modeling and the deflection equation and validated this design with finite element analysis. The main objectives of this assignment including using axial deflection to design the bars dimensions, and using parametric design to determine the bars length. I also used FEA in this assignment and compared the analysis and math that I did to what the data from the FEA told me. 

## Analyze
### Design of Bar
* To begin my design of the bar I first chose the diameter of 0.25 inches. Since the bar is circular the diameter is the only dimension necessary for me to select. After determining the diameter I calculated the cross sectional area of the bar.
<img width="2192" height="1180" alt="image" src="https://github.com/user-attachments/assets/4588ee40-65b1-4985-b445-e8afe3c0ca72" />


* I then began to parametrically model my bar. I started out with a simple circle then began adding equations and values into SolidWorks. The first equation I inputted into CAD was the equation of tension elongation. I then proceeded to assign values to the equation such as the given maximum deflection of the bar, my chosen force of 400 pounds, Young's Modulus of 10x10^6, and the cross sectional area that was calculated. This equation was then used to solve for the length of the bar.
<img width="2078" height="920" alt="image" src="https://github.com/user-attachments/assets/a2cc4424-5a01-464b-ad81-6abcf4496810" />
<img width="1748" height="874" alt="image" src="https://github.com/user-attachments/assets/a4dfda7b-b162-402e-9bfa-7e02bf82e49e" />
* Through parametric modeling the length that was calculated was similar to the length I calculated through hand math.
<img width="1898" height="710" alt="image" src="https://github.com/user-attachments/assets/02982deb-0c64-4af9-822c-f07b80dbd5ae" />

### FEA 
* The next part of the assignment was to conduct FEA on the bar. I started by assigning Aluminum alloy as the material of the bar then I assigned a fixed fixture at one end and 400 pounds of force at the other end. I then meshed the bar using a mesh size in the middle of fine and coarse. 
<img width="2202" height="712" alt="image" src="https://github.com/user-attachments/assets/ca9a445b-280a-4f9e-afd6-3895c25eb491" />
<img width="2166" height="890" alt="image" src="https://github.com/user-attachments/assets/57b970e7-529f-414c-8726-020fa3b6329a" />
* After meshing the bar I ran the simulation and collected data from the deflection map, stress map, and a safety factor map. The deflection map shows that the deflection is below the maximum deflection that was specified in the assignment. The stress map shows that the maximum stress of 8.58 ksi is less than the maximum strength of Aluminum which is 40 ksi. The factor of safety for the bar was 0.4. 
<img width="1762" height="1006" alt="image" src="https://github.com/user-attachments/assets/acdf1948-da6e-4652-8483-d2e8a912ed9a" />
<img width="1868" height="1024" alt="image" src="https://github.com/user-attachments/assets/1b9bfc90-5b52-4c77-ae3b-0b97329f73cf" />
<img width="1798" height="1012" alt="image" src="https://github.com/user-attachments/assets/a5656476-4216-4a5e-a7f5-b5b3b8e25998" />


## Decide
### Design Reflection 
* The maximum deflection from my hand calculation and the FEA done was very similar. The percent difference was minimal at % 0.31. The two values being so similar could be because of numerous reasons. One reason is that this system is a simple bar with a axial load and a fixed end, there is not much room for error in the hand calculation. Another reason could be that because the system is so simple with the bar geometry being consistent throughout the model a fine mesh is not needed in order to get an accurate calculation. For this design I would trust the FEA in CAD more because it is such a simple model that the computer would be able to easily calculate the correct deflection. With hand calculations sometimes units are misplaced or there is error in math so with a problem like this I would trust the FEA more.
<img width="2556" height="424" alt="image" src="https://github.com/user-attachments/assets/3757e66f-188b-4e24-82e6-2ca14a56029a" />

### Pin Hole 
* For this part of the assignment I was tasked with calculated whether or not the bar would still be within the safety factor if a hole was placed on the left side of the bar. The nominal stress obtained from FEA was 14.5 Mpa. This stress was then added to the K value in order to get the maximum stress on the bar close to the hole. The K value was obtained from the Machinery's Handbook. This value was then converted to ksi and divided by the yield strength of Aluminum which resulted in a safety factor of 5.87. The conclusion from this is that even with a hole the bar would have a fairly high safety factor.
<img width="2492" height="836" alt="image" src="https://github.com/user-attachments/assets/5378b944-f45c-4c01-b614-cae0536eea8e" /> 


## Communicate
### Lessons Learned 
* I learned many lessons throughout this assignment. I watched videos in order to learn how to parametrically model in SolidWorks and had to figure out how to assign different variables to the model. One significant mistake I made was not converting units in some of my calculations which resulted in inconsistent numbers. I also had to learn how to run FEA in SolidWorks. On my first time running the simulation I had forgotten to assign the material so I was unable to run the simulation. After running the simulation I had to change the units in the plots to depict what units I was looking at in my assignment. 
* I spent 5 hours on this assignment. 

