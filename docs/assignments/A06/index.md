# A6 – Bracket Drawing 

## Objective
* The objective of this assignment was to create a engineering drawing for the bracket that was designed in the previous assignment. For this assignment I was required to parametrically model the bracket I designed in the last assignment using the dimensions I calculated. After doing this I used this file to make an engineering drawing and also assigning tolerances to all of the features. At the end of the document I explained what equation drove my dimension decisions and also the reasoning between tighter and looser tolerances for different features. 

## Analyze
### Feature A
* For feature A I used the dimensions that I had calculated and decided on in the previous assignment which was a diameter of 0.5 inches and a length of 0.6 inches.
<img width="1138" height="778" alt="image" src="https://github.com/user-attachments/assets/c42fc387-995e-4f5d-895b-a25999cabb13" />

### Feature B 
* For Feature B I dimensioned the feature with a width of 0.35 inches, a length of 1 inch and a height of 0.2 inches.
<img width="772" height="1122" alt="image" src="https://github.com/user-attachments/assets/506844c9-eb20-4a83-940e-2fbd1326831e" />

### Feature C
* Feature C was modeled with a height of 0.4 inches, a width of 0.83 inches and a length of 1.72 inches. 
<img width="1686" height="968" alt="image" src="https://github.com/user-attachments/assets/bfb19d2f-4ae3-4c98-a3f6-a397037c6d24" />

### Feature D
* Feature D was modeled with a width of 0.83 inches to line up with feature C, a height of 0.33 inches and a width of 0.3 inches.
<img width="1248" height="964" alt="image" src="https://github.com/user-attachments/assets/93858333-ed71-458c-a989-a78daf406616" />

### Feature E
* Feature E was also modeled with the width of feature D and E in mind also including a width of 0.83 inches, with a height of 0.47 inches and a length of 0.63 inches.
<img width="1348" height="998" alt="image" src="https://github.com/user-attachments/assets/1ffe7058-1f42-4e36-b0d5-99d6f917615a" />

### Full Model 
* Below is the full bracket model as an assembly
<img width="764" height="836" alt="image" src="https://github.com/user-attachments/assets/55f7cfc4-69e7-4ca0-83a5-9f82de56ef60" />
<img width="922" height="912" alt="image" src="https://github.com/user-attachments/assets/ea33dc93-8d07-42ae-8c78-723f06823b6c" />


[CAD File](Bracket%20Drawing-A6.SLDPRT)

## Decide
### Bracket Drawing 
[Bracket Drawing](BracketDrawing-A6.SLDDRW)

## Communicate 
* One analytical equation that I used to drive a dimension was the stress equation to decide on the length of feature E. The stress equation controlled the length dimension because it required a longer length than the stiffness equation. I typed in the equation in the equation part of SolidWorks and assigned definitions to the variables. I then assigned width and height dimensions of the part on the model giving the equation some constraints to go off of. This allowed SolidWorks to model the rest of the feature based off of the already given constraints.
* I applied a tighter tolerance to the cutout section in the bracket this section is a critical feature because this is where the mount will slide into where it's going to be mounted. If the sizing of the cutout is too small then the mount will not be able to slide in and if the cutout is too large then the bracket will not stay on there and the bracket will not be secure resulting in the bracket to fail. I applied a loose tolerance around the circular extrusion because this is a non critical part. The circular extrusion is required to be a certain dimension so it will hold the force of the polyester stray but it not required to have a specific fit for the strap as a result I put a looser tolerance. 
* I spent 3 hours on this assignment
  
