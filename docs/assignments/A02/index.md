# A2 – Truss Stress Analysis

## Objective
* The objective of this assignment was to design a planar truss using A500 steel using the design constraints given and my knowledge of solid mechanics. Throughout this assignment I will create free body diagrams for joints and critical pins after sketching an initial design for my truss system. I will calculate the required cross sectional area of the truss elements with the safety factor. I will also determine the pin size using shear forces and the safety factor. For both the truss and the pin I will calculate an estimated weight for them and I will then model these elements in CAD and compare the calculated to the actual weight. 

## Analyze
### Truss Structure and Free Body Diagrams 
* For my truss system I chose to simply connect the different points of the system and then add two support trusses across the center in order to add more support. I then drew free body diagrams for each of the 5 joints and solved for internal forces of the truss system. In order to solve for internal forces I first had to solve for external forces by using the two supports given the roller and the pin support. Using the external forces and the dimensions of the truss system that were already given in the problem I was able to solve for all the internal forces first symbolically then numerically. 
<img width="2320" height="2892" alt="image" src="https://github.com/user-attachments/assets/a4abcf90-22d7-4b7f-82b8-6dd4431313f4" />
<img width="2432" height="1396" alt="image" src="https://github.com/user-attachments/assets/c1e8556d-2b44-422e-bcb1-32102b291527" />

### Cross Sectional Area of Truss
* To calculate the required cross sectional area of the truss I first selected the largest internal force because this will be the largest force the truss will have to handle. I was given a safety factor to meet and the material which I was able to find the yield strength from. Using the safety factor and yield strength I was able to calculate how much stress the truss is allowed to experience. I used this value and the maximum internal force that the truss will experience to calculate the cross sectional area needed. To calculate the weight I calculated the mass by gravity. To find the mass I first had to find the volume which was the cross sectional area times the length I found by adding up the lengths of all the trusses. I multiplied the calculated volume by the density of A500 steel in order to find the mass. I then multiplied the mass by gravity to find the weight of the truss system. 
<img width="1836" height="1484" alt="image" src="https://github.com/user-attachments/assets/51351c20-13a5-46d7-861f-6f210109a072" />


## Decide
### Pin Cross Sectional Area 
* In this portion of the assignment I used the yield shear strength given to  calculate the cross sectional area of the pins used for the truss system. For this calculation I set up a single shear system and designed the pin to have a safety factor of 4. I first drew a free body diagram demonstrating the forces that the pin would experience. I used the shear force equation to solve for area and also made sure to multiple the force by the safety factor and to use the largest force that the pin would experience by the trusses. I then calculated the pin weight using the same equation used for the trusses, mass time gravity. To find mass I had to multiple the cross sectional area by an estimated length that I chose which was 0.6 cm, I converted the volume into inches and then multiplied it by the density given in order to calculate the mass. Using this calculated mass I multiplied it by gravity in order to find the estimated weight of the pin.
<img width="2104" height="1676" alt="image" src="https://github.com/user-attachments/assets/dc041d8b-e165-43a9-8b6d-f933645bc4eb" />

* I then created a CAD model of my truss system in SolidWorks by modeling the pins and truss separately and then together in an assembly. I used the dimensions that I calculated throughout this assignment to create the trusses together and then added in the pins as one full assembly. I also assigned the designated material to each part in order to get a more accurate weight number. The weight that I predicted deferred slightly from what was noted in mass properties in CAD but the predicted weight was a good estimation to the weight of the actual truss.
<img width="2092" height="848" alt="image" src="https://github.com/user-attachments/assets/8e516522-3e7e-4f94-bb64-f0c4dd73b8b1" />
<img width="1592" height="818" alt="image" src="https://github.com/user-attachments/assets/c334bcfe-a482-446c-9f22-03be8ba3003d" />
[Pin CAD File](Pin-A2.SLDPRT)
[Truss CAD File](Truss-A2.SLDPRT) 



## Communicate
### Lessons Learned 
* I learned many throughout the designing of the truss system in this assignment. I learned how to CAD a truss system and assign a material in order to get a measurement of it's weight. I also learned how to hand calculate weight through cross sectional area of a material and it's density. I also learned how to calculate the cross sectional area of a truss by using the stress equation, the yield strength, and the largest force experienced by the truss. I also was learned how to calculate the cross sectional area of the pin using a single shear system and identify what those forces are that are acting on the pin. 
* I spent 6 hours on this assignment. 

