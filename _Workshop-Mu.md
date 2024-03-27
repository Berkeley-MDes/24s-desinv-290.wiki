by SUN Yuhang & LESLIE Monica
# Automated floorplan generation with PlanFinder

_[include a "splash image" here]_

_The authors of this workshop should remove any placeholder text (in italics), and replace this with their own content._

_NOTE: To preserve the links here on our class wiki, you can adjust the 'placeholder workshop title', but **do not rename this page**._

## Rationale & Intended Outcomes
_add a brief statement of your motivation for the workshop here, as well as a short description of what you expect your peers to get out of it._


## Resources
* [PlanFinder](https://www.planfinder.xyz/)

* Related articles: 
[Automated floorplan generation in architectural design: A review of methods and applications](https://www.sciencedirect.com/science/article/abs/pii/S0926580522002588#bb0050)

_this section should enumerate useful resources related to your workshop. this may include materials that students should download in advance, sample files, as well as links to external learning resources and/or documentation._


## Preparatory Steps
* Install Rhino 7(**Other versions of Rhino does not work for this workshop**)
* Install [PlanFinder](https://www.planfinder.xyz/) for Rhino 7 
![](https://github.com/yhsunhelen/minor-project-PIcture/blob/main/download%20Rhino%20planfinder.png)
* The appearance of the following icons indicates that you have successfully installed
![](https://github.com/yhsunhelen/minor-project-PIcture/blob/main/Planfunction.png)
_this section should list any steps that your peers should take in advance of your workshop. if there are files to download or software to install, describe this here. links should be provided in the 'resources' section above._



## Walkthrough
### Part 1: Generate furniture using the furnish function
**Furnish uses Machine Learning to predict room functions, locations of doors, and furniture.**
* Open your Rhino 7 and rawing a outer boundary more than 10 square meters.
* Click "Furnish" and select the internal wall and entrance as instructed

![](https://github.com/yhsunhelen/minor-project-PIcture/blob/main/Furnish1.png)
* change the position of the entrance on the input -> point/ change the position of facades in the input -> facade
* Generate a 3D plan in rhino on Bake -> 3D

![](https://github.com/yhsunhelen/minor-project-PIcture/blob/main/Furnish3.png)
* Adjusting your requirements for the room furniture layout, then click "OK" to generate the floor plan.

![](https://github.com/yhsunhelen/minor-project-PIcture/blob/main/Furnishin4.png)

### Part 2: Using Fit to find Floor Plan
**Fit ranks a library of many apartment floor plans to the input given by the user and displays the best fits**
*  Drawing an outer boundary and click "Fit" to generate possible floor plans as instructed
![](https://github.com/yhsunhelen/minor-project-PIcture/blob/main/FitPlan1.png)
*  Change the "input" and "filter" to browse through the options
![](https://github.com/yhsunhelen/minor-project-PIcture/blob/main/FitPlan2.png)
*  Click on the room to individually change its layout plan
![](https://github.com/yhsunhelen/minor-project-PIcture/blob/main/FitPlan3.png)
*  Comparing different floor plan
![](https://github.com/yhsunhelen/minor-project-PIcture/blob/main/FitPlan4.png)


### Part 3: Generating for unusual shape
**With an outer boundary and desired room counts,"Generate" use an algorithm generates one or multiple floor plan options**
*  Use a **polyline** to draw an irregular closed shape as a outer boundary
![](https://github.com/yhsunhelen/minor-project-PIcture/blob/main/generate1.png)
*  Use the "Generate" function to create irregular room floor plans, and change pick your options similar to the previous steps
![](https://github.com/yhsunhelen/minor-project-PIcture/blob/main/generate2.png)
_this in the "main" body of your workshop, and should articulate any background knowledge, and also offer a step-by-step of any procedures. we expect this section to be richly illustrated with helpful diagrams, screenshots, images of results, and anything else that might support your audience's learning. we strongly suggest organizing this section into sub-sections according to the needs of your topic._




# Problem Set
_write a brief (1-2 sentence) overview of your problem set here._

## Learning Objectives & Outcomes
_enumerate the learning objectives for the problem set here. by reading this, your audience should understand what you're hoping they take away from the exercise._

## Deliverables
_enumerate the concrete deliverables for the problem set here. by reading this, your audience should understand what they'll make/do, and what they'll turn in._

## Guidelines
_this is the "main" body of the problem set - articulate the steps to complete the problem set here. by reading this, your audience should understand what they should do. these steps should take a typical student of the class no more than 30m to complete._

## Rubric
_describe how student work should be evaluated here. using a scale of 1-10, articulate the features/qualities of work you expect to see. on-time and complete work of minimal quality should receive no less than a 6/10, while a 10/10 should be reserved for work that is truly excellent._



