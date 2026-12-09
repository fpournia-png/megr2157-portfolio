# A5 – Bracket Design 

## Objective
The objective of this assignment is to determine the dimensions for a bracket by analyzing normal stress, bending stress and stiffness equations and using the strength of the material. Free Body diagrams will be created in order to analyze the different forces on each feature of the bracket. Known and unknown variables, assumptions, and algebraic models will be established in order to come to the conclusion of the correct dimensions for each feature. Perform stiffness analysis to establish a minimum dimension based on the deflection constraints given. Stress and stiffness analyses will be compared in order to make sure both constraints are met. Multiview sketches will be created in order to show what dimensions have been defined for each feature. Key engineering lessons learned throughout this process will also be documented. 


## Analyze

### Features: 
 <img width="382" height="345" alt="image" src="https://github.com/user-attachments/assets/1bfa78e5-10ec-48e4-8410-d5abd8e63c25" /> 
 * Several overall values I was given the option to assign. For force I chose 600 pounds and the material I chose was steel. 

### Feature A
* The first feature I worked on designing was feature A. I started with calculating the stress then the stiffness. I wrote out known and unknown values, including the calculated angular velocity, a length that I chose and assigned myself, and the yield strength of the material I chose. First I used the bending stress, torsional shear stress equation and yield strength to solve for shear stress. Then I used the shear shear stress equation and solved for the radius then plugged in the numbers that I had solved for. After solving for the radius I doubled the value to find the diameter, for the other dimensions of the feature I already chose those myself which were a length of 1.5 inches. I then solved for stiffness of the feature started with my known values which were the same as before except for the added Elastic Modulus for steel and the maximum deflection value. For stiffness I solved for moment of inertia and radius in order to find the dimensions necessary to design the feature I used the moment of inertia equation for cantilever beam and the equation for make deflection. I used the moment of inertia equation and plugged in the max deflection value to solve for the radius and then took the radius value and doubled it to find the diameter. After calculating the minimum diameter for the feature under both stress and stiffness I chose the largest diameter calculated because it requires more enforcement. As a result I chose the diameter of 0.516 inches from the stiffness equation because it required a larger minimum diameter than the stress calculations. 
<img width="2168" height="2428" alt="image" src="https://github.com/user-attachments/assets/44fbcb90-dfe2-41ed-a395-f64045bfed6e" />


### Feature B 
* After Feature A I began designing Feature B. Feature B is loaded axially not like a cantilever beam in feature A. I first listed knowns and unknowns and assumptions that were related to this feature. The values were the same values that were used for the previous feature as the material and force does not change throughout the problem. I first solved for stress. In order to find the dimensions necessary for forces under stress I first drew a free body diagram and summed up the forces in the y direction. I then used the stress equation and the equation for allowable stress in order to solve for the minimum area for the feature. I then solved for the minimum area while taking stiffness into account. In order to solve for stiffness I solved for area using the elongation equation and then plugged in the values necessary to get the area. I compared the minimum area values for both stiffness and stress and chose the largest required value which was 0.133 in for stress. 
* <img width="1936" height="1548" alt="image" src="https://github.com/user-attachments/assets/c07b85fc-9e13-412e-8482-e47ce1730795" />

 
### Feature C 
* I then solved for the dimensions of feature C, I started out with writing out my knowns, unknowns and assumptions. I then drew out a free body diagram in order to understand what forces were acting on the feature. This feature is a simply supported beam with a load at its center. Using the free body diagram I solved for forces in the y direction and used this to evaluate by stiffness and stress. I first solved for stress using the same equation as feature A which combined the bending stress equation with the torsional shear stress equation, and the yield strength equation in order to solve for shear stress. Using the shear stress valued that I solved for I plugged this value into the max stress equation to solve for a length of 0.133 in. I then solved for stiffness using the elongation equation and the moment of inertia equation in order to solve for length. After solving for both stress and stiffness the largest length was 0.133 inch that was solved for with stress so I decided to select a length of 0.133 inches for Feature C.
<img width="2524" height="1912" alt="image" src="https://github.com/user-attachments/assets/fd3ea5ee-6804-4340-9329-11f2b6edf8d5" />

### Feature D
* I then solved for the dimensions of feature D starting off with writing down the knowns, unknowns and assumptions. I then drew out a free body diagram to get a full understanding of what forces are acting on the feature. I first used the forces that resulted in stress to solve for the dimension of thickness. I used the allowable stress equation and the equation for torque to solve for thickness. I then solved the feature for the stiffness. I used the equation for elongation in order to solve for thickness. After solving for both stress and stiffness I picked the largest thickness value that I determined which was 0.053 inches which got calculated from the stress equation.
<img width="2184" height="1308" alt="image" src="https://github.com/user-attachments/assets/a1568b23-743e-42e7-b387-2a43e7835812" />


### Feature E 
* The last feature that I solved for the dimensions was feature E which started out with writing down all my knowns unknowns and assumptions. This included my unknowns of length bas and height and the assumption that the load acts at the center of the feature. I then drew out my free body diagram in order to get a sense of the forces acting on the feature, after I solved for the forces in the y direction which helped me throughout solving for the dimensions in the rest of the problem. I first used the stress equation to solve for height by using the force acting on the feature and the allowable stress. Afterwards I solved for the height in relation to forces involving stiffness. I used the elongation equation, the force value, the max strain, and Modulus of Elasticity in order to solve for height. 
<img width="2160" height="1268" alt="image" src="https://github.com/user-attachments/assets/cf79c40b-d9d5-4e2c-9c86-df7463cedda6" />

## Decide
### Multiview sketches 
<img width="2528" height="1660" alt="image" src="https://github.com/user-attachments/assets/3fc2fc3f-2ec1-4018-8889-be8c87eadb6a" /> 
<img width="1888" height="1376" alt="image" src="https://github.com/user-attachments/assets/36730268-95ed-4c5f-90d2-bdd3c7e30629" />

## Communicate
### Lessons Learned 
* Governing failure mode: For feature E the governing failure mode was stress. The required dimension for stress was 0.053 while for stiffness it was 0.0033, this is a difference of 0.0497. The feature was designed with the dimensions calculated with stress because that is the force that requires a larger dimension.
* Error propagation: The length of feature C D and E should all be the same as they are situated on the same block. No none of the later features changed the earlier features dimensions because the later dimensions were designed with the earlier already chosen lengths in mind. This allowed the other features to be designed around so there were no changes back and forth.
* Assumption sensitivity: One assumption I made was that the direct shear is neglected. This would definitely affect my final dimensions because this is another pressure that I would have had to taken into account in my calculations and would have results in larger dimensions. 
* I spent 8 hours on this assignment. 

