# A4 – Motor Mount 

## Objective
* In this assignment the goal is to design a motor mount that meets specific specifications. The motor specified is a brushed 24V DC gear motor, this motor is attached to a rigid wall. The mount created must have 2 features one attached to the wall and one where the motor attaches. First each feature is designed yield strength and then a maximum deflection of 0.30 mm, with a safety factor factor of 3 and a chosen material of ether PLA, ABS, or PETG. Throughout the design process free body diagrams and equations for beam calculations are used in order to estimate the dimensions and geometry of the motor mount.
 <img width="376" height="230" alt="image" src="https://github.com/user-attachments/assets/952130fb-8b99-4081-acc9-50f96b7bab03" />

## Analyze
### Feature 1 
* The first feature designed was the part of the mount that has the motor attached to it and hanging. For my motor mount I chose the materials of ABS as it is relatively cheap but light and strong; the yield strength of ABS is 40 MPa. I chose a force of 300 Newtons, a preliminary length of 40 mm and a base of 45 mm and solved for the height keeping a safety factor of 3 in mind. I first drew out a free body diagram where I indicated where the force of the motor would be and how it would impact the dimension of the feature, the 300 newton force creates a moment arm around the mounting point. I first used the bending stress and moment of inertia equation to solve for allowable stress, then I solved for allowable stress by using the yield strength of ABS. After solving for both equations I entered the value calculated for allowable stress into the original bending stress equation I had solved for and used this equation to solve for height. Then I used the deflection equation for beam to solve the equation for height, and plugged in the maximum deflection of 0.3 mm, the preliminary base and length, the force, and the elastic modulus of ABS. After solving for both the height using the stress equation and the deflection equation whichever height that was solved for was higher was the required height that I chose for the dimension of the feature. In this feature the deflection required a higher height value of 14.17 mm, so that is the height I chose for feature. The base and length of 45 mm and 40 mm that I originally chose were adequate enough for the feature so those are the dimensions I finalized feature A with.
 <img width="2176" height="1992" alt="image" src="https://github.com/user-attachments/assets/af5f0518-c1b1-4660-a789-2e4ef8e20faa" />

### Feature 2 
* The second feature is the component of the mount that is mounted directly to the wall and has the second feature attached to it. For this feature I used the same material as feature 1, ABS, which has a Elastic Modulus of 2000 MPa and a yield strength of 40 MPa. In this scenario I also solved for a max deflection for 0.30 mm, a force of 300 N, and a safety factor of 3. For my preliminary base I specified 45 mm, for the length I selected a length of 30 mm and I solved for the minimum height needed to meet the requirements of the design. I first drew a free body diagram in order to understand what forces would be acting on the feature. I then solved for the height using the stress equation that was previously solved for in feature 1. I used the yield strength and safety factor to calculate the allowable stress, then plugged the allowable stress along with the force, length, and base into the height equation. After solving for stress I solved for deflection using the same equation from feature 1 that solved for height. In this equation I plugged in the force, length, base, minimum deflection, and Elastic Modulus. Once I also solved the minimum deflection for a height dimension I compared the dimension with the height found from the stress equation. The maximum deflection required more height so I chose a height of 10.63 mm.
<img width="2060" height="1508" alt="image" src="https://github.com/user-attachments/assets/a6211c5a-cc0b-4822-81f1-548998d6e54e" />

 
## Decide
### Isometric Drawing 
<img width="1632" height="1184" alt="image" src="https://github.com/user-attachments/assets/d0ae9a4c-cfb2-4581-ac38-96e2d04fc79e" />

## Communicate
### CAD File
<img width="1358" height="848" alt="image" src="https://github.com/user-attachments/assets/2e24ea23-f8ed-456e-a1b5-1941422850e0" /> 

[CAD File](Motor%20Mount-A4.SLDPRT)


