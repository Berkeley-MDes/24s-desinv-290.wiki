by SUN Yuhang & LESLIE Monica
# Automated floorplan generation with PlanFinder
![](https://github.com/yhsunhelen/minor-project-PIcture/blob/main/24.03.22.gif)

## Rationale & Intended Outcomes
In this workshop, we will explore the application of PlanFinder, which is based on principles of diffusion, to generate floor plans automatic. By utilizing PlanFinder in Rhino 7, you'll not only learn how to gain a reference for developing your own floor plans but also deepen your understanding of floor plan generation methods and applications.

The main aim for this workshop is to streamline the floor planning workflow and improve design efficiency. Everyone will gain practical experience with new ML technology, allowing you to create floor plans with unparalleled speed and precision.

## Resources
* [PlanFinder](https://www.planfinder.xyz/)

* Related articles: 
[Automated floorplan generation in architectural design: A review of methods and applications](https://www.sciencedirect.com/science/article/abs/pii/S0926580522002588#bb0050)


## Preparatory Steps
* Install Rhino 7(**Other versions of Rhino does not work for this workshop**)
* Install [PlanFinder](https://www.planfinder.xyz/) for Rhino 7 
![](https://github.com/yhsunhelen/minor-project-PIcture/blob/main/download%20Rhino%20planfinder.png)
* The appearance of the following icons indicates that you have successfully installed
![](https://github.com/yhsunhelen/minor-project-PIcture/blob/main/Planfunction.png)


## Walkthrough
### Part 1: Generate furniture using the furnish function
**Furnish uses Machine Learning to predict room functions, locations of doors, and furniture.**
* Open your Rhino 7 and drawing a outer boundary more than 10 square meters.
* Click "Furnish" and select the internal wall and entrance as instructed

![](https://github.com/yhsunhelen/minor-project-PIcture/blob/main/Furnish1.png)
* change the position of the entrance on the input -> point/ change the position of facades in the input -> facade
* Generate a 3D plan in rhino on Bake -> 3D

![](https://github.com/yhsunhelen/minor-project-PIcture/blob/main/Furnish3.png)
* Adjusting your requirements for the room furniture floorplan, then click "OK" to generate the floor plan.

![](https://github.com/yhsunhelen/minor-project-PIcture/blob/main/Furnishin4.png)

### Part 2: Using Fit to find Floor Plan
**Fit ranks a library of many apartment floor plans to the input given by the user and displays the best fits**
*  Drawing an outer boundary and click "Fit" to generate possible floor plans as instructed
![](https://github.com/yhsunhelen/minor-project-PIcture/blob/main/FitPlan1.png)
*  Change the "input" and "filter" to browse through the options
![](https://github.com/yhsunhelen/minor-project-PIcture/blob/main/FitPlan2.png)
*  Click on the room to individually change its floor plan
![](https://github.com/yhsunhelen/minor-project-PIcture/blob/main/FitPlan3.png)
*  Comparing different floor plan
![](https://github.com/yhsunhelen/minor-project-PIcture/blob/main/FitPlan4.png)


### Part 3: Generating for unusual shape
**With an outer boundary and desired room counts,"Generate" use an algorithm generates one or multiple floor plan options**
*  Use a **polyline** to draw an irregular closed shape as a outer boundary
![](https://github.com/yhsunhelen/minor-project-PIcture/blob/main/generate1.png)
*  Use the "Generate" function to create irregular room floor plans, and change pick your options similar to the previous steps
![](https://github.com/yhsunhelen/minor-project-PIcture/blob/main/generate2.png)


# Problem Set
In this problem set, students can use the PlanFinder's database and algorithms to generate floor plans for interior furniture and walls based on the outer boundary of existing rooms.

## Learning Objectives & Outcomes
* Practice using an automated floor plan generation tool
* Learn about the lineage of automating floor plans in architecture
* Understand how floor plan automation can be used in the design process
* Learn about the machine learning methods used to create these tools


## Deliverables
1. Generate the interior floor plan of the house based on the outline in Rhino7 and make modifications with PlanFinder
2. Using PlanFinder to generate editable 3D floor plans 

## Guidelines
_this is the "main" body of the problem set - articulate the steps to complete the problem set here. by reading this, your audience should understand what they should do. these steps should take a typical student of the class no more than 30m to complete._

## Rubric
_describe how student work should be evaluated here. using a scale of 1-10, articulate the features/qualities of work you expect to see. on-time and complete work of minimal quality should receive no less than a 6/10, while a 10/10 should be reserved for work that is truly excellent._



