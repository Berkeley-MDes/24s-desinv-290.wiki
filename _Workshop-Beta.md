by CAI Wenzhuo (Vence) & ZHAO Wenteng
# Interactive Webpage Animation

_[include a "splash image" here]_

_The authors of this workshop should remove any placeholder text (in italics), and replace this with their own content._

_NOTE: To preserve the links here on our class wiki, you can adjust the 'placeholder workshop title', but **do not rename this page**._

## Rationale & Intended Outcomes
As an architecture student, having your own portfolio website undoubtedly becomes a plus on the job-hunting journey. Moreover, the connection between architecture and web animations is very close; it can help us explain our designs more intuitively and clearly, such as diagrams. Compared to 2D picture displays, web animations are undoubtedly more vivid and attractive. Therefore, our project is based on web animations to build a complete website, and we added interactive elements between the viewer and the website to let the viewer better understand our project.

In the workshop we are going to briefly illustrate the basic logic of webpage animation based on Spline.design and make a simple interactive webpage animation. Then turn the webpage animation via Visual Studio Code with more interactive choices.


## Resources
* See spline documentation to learn more about spline: [Spline Docs](https://docs.spline.design/)
* Learning how to export spline scene to code: [Exporting as Code](https://docs.spline.design/77c32288501a479fa8bc5e787f1e0878)
* Learning Spline API: [@splinetool/runtime - npm](https://www.npmjs.com/package/@splinetool/runtime)


## Preparatory Steps
* Sign up a spline account. Subscribe $12/month.(Optional, only if you want to use special materials and AI prompt)
* Install Spline for Windows. You can also use their website design page.
* Export your Rhino model to .stl file if you want to use your own model as the base.
* Download and install Visual Studio Code.
* Download and install Node.js and NPM.
* Install Live-server in VS Code extension.



## Walkthrough
### **Part 1: About Spline**
1. Open https://spline.design/ and create a new file.
<img src="https://github.com/Wenteng812/pic/blob/main/01.png" width="100%">

2. Draw a cube.
<img src="https://github.com/Wenteng812/pic/blob/main/02.png" width="100%">

3. Give it a state.
<img src="https://github.com/Wenteng812/pic/blob/main/03.png" width="100%">

4. Make some changes to the cube in the new state including moving, displacement, new material, light condition, etc. You should see the difference when you switch between the states.
<img src="https://github.com/Wenteng812/pic/blob/main/04.png" width="100%">

5. Create a new event and choose transition. The event acts like a bridge connects each different states. You also can choose different command to trigger the event. Set the transaction from basic state to state.
<img src="https://github.com/Wenteng812/pic/blob/main/05.png" width="100%">

6. Click play then you will see the changes.
<img src="https://github.com/Wenteng812/pic/blob/main/06.gif" width="100%">

7. Open the url provided below and make some changes (if u want), this is an animation we made with those basic functions in Spline. We gonna use it to build our own website. https://app.spline.design/file/73bcd617-94bd-41b5-ae6b-6c92404f2d61
<img src="https://github.com/Wenteng812/pic/blob/main/07.gif" width="100%">

**Tips for making this animation:**
* Export the rhino file with origin.
* CTRL+G could group the geometries.
* Group command would reset the gumball direction.
* The front view of look at event is the direction of the blue axis.
* CTRL+ALT then select the group on the left layer could change its gumball. 
* For creating a new block in animation. You could try to hide the cube in its basic state.
* Target of the event could be other geometries.
* Multiple events on one geometry might not work.
* On hover in Export/Playsetting sometime works better than look at.

### **Part 2: Implement in code**
1. Duplicate spline file
<img width="429" alt="1709793078181" src="https://github.com/Berkeley-MDes/24s-desinv-290/assets/97841755/2c50c288-31ec-4ff1-9921-e6ae2ed1bdcd">

2. Export in code ZIP file
- Select Code Export(Beta)
- Select Vanilla js
- Download ZIP file
<img width="383" alt="1709793115549" src="https://github.com/Berkeley-MDes/24s-desinv-290/assets/97841755/f2b84dee-6344-4561-8765-9d092f55c7fb">

3. Unzip and Open the code folder in VS Code and then:
- open a new terminal
- run code:
<pre>
npm install @splinetool/runtime
</pre>
4. Change main.js
- Open file: src/main.js
- copy and paste the following code: (make sure to save file after changing)
<details>
<summary>main.js</summary>

```javascript
import { Application } from '@splinetool/runtime';

// make sure you have a canvas in the body
const canvas = document.getElementById('canvas3d');

// start the application and load the scene
const spline = new Application(canvas);
let eventToggled = false;
let eventToggled2 = false;
let eventToggled3 = false;


spline
	.load('https://prod.spline.design/vAAb1dyoihj8PFb5/scene.splinecode')
	.then(() => {

		//console log all objects and events
		const allObjects = spline.getAllObjects();
		console.log('all objects:', allObjects);
		
		const splineEvents = spline.getSplineEvents();
		console.log('all events:', splineEvents);

		//human perspective button
		const perspectiveButton = document.getElementById('perspective-button');
		perspectiveButton.addEventListener('click', function() {
			console.log('clicked')
  		if (eventToggled) {
    		spline.emitEvent('mouseDown', 'Cube 3'); 
    		eventToggled = false;
  		} else {

    		spline.emitEventReverse('mouseDown', 'Cube 3'); 
    		eventToggled = true;
  		}	
		});
		
		//scene buttons
  		const sceneButton1 = document.getElementById('scene1');
  		sceneButton1.addEventListener('click', function() {
			
    		if (eventToggled2) {
      			spline.emitEvent('mouseDown', 'Cube 2'); 
      			eventToggled2 = false;
    		}else {
      			spline.emitEventReverse('mouseDown', 'Cube 2'); 
      			eventToggled2 = true;
    		} 

			if (eventToggled3) {
				spline.emitEvent('mouseDown', 'Cube'); 
				eventToggled3 = false;
		  	}else {
				spline.emitEventReverse('mouseDown', 'Cube'); 
				eventToggled3 = true;
		  	} 
  		});

		const sceneButton2 = document.getElementById('scene2');
  			sceneButton2.addEventListener('click', function() {
    		if (eventToggled2) {
      			spline.emitEvent('mouseDown', 'Cube 2'); 
      			eventToggled2 = false;
				eventToggled3 = true;
    		}else {
      			spline.emitEventReverse('mouseDown', 'Cube 2'); 
      			eventToggled2 = true;
				eventToggled3 = false;
    		} 

			if (eventToggled3) {
				spline.emitEvent('mouseDown', 'Cube'); 
		  	}else {
				spline.emitEventReverse('mouseDown', 'Cube'); 
		  	} 
  		});


	});

```

</details>

5. Change the index.html file:
- Go to file: index.html
- copy and paste the following code: (make sure to save file after changing)
<details>
<summary>index.html</summary>

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link rel="stylesheet" href="./src/styles.css" />
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Josefin+Sans:ital,wght@0,100..700;1,100..700&display=swap" rel="stylesheet">
    <style>.logo{position:absolute;bottom:16px;right:16px;width:32px;height:32px;z-index:2;background-image:url(https://app.spline.design/_assets/_icons/icon_favicon32x32.png);background-size:cover;}.logo:hover{opacity:0.8;}</style>
  </head>
  <body>
    <section id="text">
      <h1>Mission Rock Building Animation</h1>
      <div class="scene">
        <p id="scene1">/Scene #1</p>
        <p id="scene2">/Scene #2</p>
      </div>
      <p id="paragraph">Studio Gang facilitated the collaboration among the architects of the Phase One buildings — Henning Larsen, MVRDV, and WORKac. Mission Rock will transform the industrialized area into a vibrant thoroughfare to a new waterfront park.</p>
      <p id="copyright">Interactive Webpage - Minor Project - WenTeng Zhao & Wenzhuo(Vence) Cai</p>
    </section>

    <div class="perspective">
      <div id="perspective-button">blue box: human perspective</div>
    </div>

    <canvas id="canvas3d"></canvas>
    <a class="logo" href="https://spline.design"></a>
    <!-- Import maps polyfill -->
    <!-- Remove this when import maps will be widely supported -->
    <script async src="https://unpkg.com/es-module-shims@1.3.6/dist/es-module-shims.js"></script>
    <script type="importmap">
      {
        "imports": {
          "@splinetool/runtime": "https://unpkg.com/@splinetool/runtime@1.0.54/build/runtime.js"
        }
      }
    </script>
    <script type="module" src="./src/main.js"></script>
  </body>
</html>
```
</details>

6. Change the style.css file:
- open file: src/style.css
- copy and paste following code: (make sure to save file after changing)

<details>
<summary>style.css</summary>

```css
body {
  margin: 0;
  background-color: #B1ADE5;
}
html,
body {
  height: 100%;
	overflow: hidden;
  font-family: "Josefin Sans", sans-serif;
}
canvas {
  display: block;
}

#canvas3d{
  position: absolute;
  left: 20%;  
}

#text{
  position: absolute;
  z-index: 10;
  max-width: 700px; 
  left: 80px;
  top: 40px;
  bottom: 40px;
  height: auto;
}

h1 {
  font-size: 3em; 
  text-transform: uppercase;
  margin-bottom: 0.5em;
  color: #383F7D;
}

p {
  font-size: 2em; 
  margin-bottom: 1em;
  line-height: 1.5;
}

#paragraph {
  color: #696CA7; 
  position: absolute;
  bottom: 80px;
}

#copyright {
  font-size: 1em;
  color: #696CA7; 
  position: absolute;
  bottom: 20px;
}

.scene{
  color: #696CA7;

}

#scene1{
  margin: 0;
  padding: 0;
}

#scene1:hover{
  color: #383F7D;
  cursor: pointer;
}

#scene2{
  margin: 0;
  padding: 0;
}

#scene2:hover{
  color: #383F7D;
  cursor: pointer;
}

#perspective-button{
  position: fixed;
  right: 100px;
  bottom: 50px;
  z-index: 20;
  color: #383F7D;
  font-size: 1em;
}

#perspective-button:hover{
  color: #383F7D;
  cursor: pointer;
  border-bottom: 2px solid #383F7D;
}
```
</details>
7. Go Live
<img width="937" alt="1709793317987" src="https://github.com/Berkeley-MDes/24s-desinv-290/assets/97841755/aaf4f688-7aff-47d4-8525-e81cf66ee1be">


# Problem Set
Students should share their animation url in Spline and build their own interactive webpage.

## Learning Objectives & Outcomes
* By studying, one can understand the underlying logic of web animations, including the basic relationships between state, event, and scene.
* Learn how to make fundamental transformation of shapes and the addition of material functions.
* Successfully import Rhino files into Spline.
* Learn how to convert the URL from Spline into animations displayed on a webpage.
* Adding interactive buttons on the webpage increases the means of interaction.
* Learning how to customize the webpage by using CSS, HTML, Javascript.


## Deliverables
* Share your own spline model url.
* Submit an interactive webpage animation gif.


## Guidelines
* Implement a spline scene and export its URL.
* Using export button to download code zip file and then open it using VScode.
* Copy and paste the sample code in your local environment(VScode).
* Make a gif to demonstrate the interactive webpage.


## Rubric
* 0 pts - No attempt.
* 6 pts - Deliverables are incomplete or submitted after the deadline.
* 9 pts - A complete set of deliverables submitted on time.
* 10 pts - All steps completed on time, with full run interactive webpage using your own models and logics



