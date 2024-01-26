by Kyle Steinfeld
# A Local Implementation of DrawFast by TLDraw

<img src="https://github.com/Berkeley-MDes/24s-desinv-290/assets/2659599/20ab3fdb-68e9-4b18-8fad-3846f79292ae" width="75%">



## Rationale & Intended Outcomes
In this workshop, we build a prototype web app using the tldraw library - a tool for creating whiteboards and other infinite canvases. By being "thrown headlong" into the world of web application development, we aim to build familiarity with and practical knowledge in developing apps for the modern web. More than developing deep knowledge, through this workshop students will **get to know what it "feels like"** to work through certain aspects of web development - such as GitHub repository cloning, command line operations, and Next.js apps. 

The primary outcome of this workshop is **a locally-running web app that integrates real-time image-to-image translation with a 'whiteboard' style drawing interface**.

After completing this workshop, students should understand:
* How to clone an existing repository in GitHub
* Basic command line interface operations
* Basic usage of Visual Studio Code
* The commands to build and run a local Next.js app


## Resources
_this section should enumerate useful resources related to your workshop. this may include materials that students should download in advance, sample files, as well as links to external learning resources and/or documentation._


## Preparatory Steps
In advance of this workshop, students should complete the following steps:
* Download and install [Visual Studio Code](https://code.visualstudio.com/download)
* Download and install [Node.js and NPM](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)
* Create a [GitHub account](https://github.com/) if you don't already have one
* Download and install [GitHub Desktop](https://desktop.github.com/)
* Create a [Fal](https://www.fal.ai/) account
* Review the steps outlined on [TLDraw's tutorial](https://tldraw.notion.site/Draw-Fast-help-038edf9a982847e19df078854c54c8dd), which this workshop is based upon.


## Walkthrough


### 1. Clone the Repo

 In GitHub Desktop:
* Go to File->Clone Repository
* In the "Repository URL" field enter: `https://github.com/tldraw/draw-fast`
* In the "Local Path" field enter the location that you store GitHub repos locally. Let's call this location the **"Repo Directory"**. If you don't know what that means, use the default location, but be sure to take note of this directory location.
* Click "clone" and wait.
* You'll know things have worked if you see stuff in the **Repo Directory** in your file browser.

<img src="https://github.com/Berkeley-MDes/24s-desinv-290/assets/2659599/f3596dfd-02fd-404b-b85f-8c61c63dcda2e" width="50%">




#### Explainer
To complete this step, we need to hold a conceptual understanding of **version control systems**, and a working understanding of "GitHub". 

GitHub is a web-based platform widely used for version control and collaborative software development. First launched in 2008 and now a subsidiary of Microsoft, GitHub hosts code repositories using Git, a distributed version control system, and offers tools for source code management, issue tracking, and code review, making it an essential resource for developers and teams working on projects ranging from small personal endeavors to large-scale enterprise applications.


### 2. Get a Fal key
To complete this step, we need to hold a conceptual understanding of a **web "microservice"**, and a working understanding of something called "Fal". 

Assuming that you already have an account set up with Fal, complete these steps in a web browser:
* Head to [`https://www.fal.ai/dashboard/keys`](https://www.fal.ai/dashboard/keys)
* Click the "Add Key" button.
* Make sure the "Scope" of this key is set to "API". Name the key whatever you'd like in the "Alias" field, and click the "Create Key" button.
* The key will now be displayed (it looks like a long string of letters and numbers). Copy this to the clipboard (you can click "copy key", and paste it into a scratch file. This is your only chance to do so - the key can not be displayed like this again.
* You'll know things have worked if you see a new entry in the "keys" list on Fal, as seen in the second screenshot below.

<img src="https://github.com/Berkeley-MDes/24s-desinv-290/assets/2659599/0009c9a1-30a2-4245-a401-5ca94415e5a9" width="50%">
<img src="https://github.com/Berkeley-MDes/24s-desinv-290/assets/2659599/d7789769-88b7-466a-9064-c5e5bf4cc3ae" width="75%">



#### Explainer

Fal is a serverless “microservice” platform that lets software developers author and run ML models on the cloud, and access these models via an API. 



### 3. Setup environment variables

Assuming that you already have Visual Studio Code installed, complete these steps:
* Open Visual Studio Code.
* Select "File->Open Folder", and open the **"Repo Directory"** established in step 1. The "explorer" view on VS Code should display something like this:

<img src="https://github.com/Berkeley-MDes/24s-desinv-290/assets/2659599/3cfd9a17-a1fb-4af1-945b-5700742833c2" width="25%">


* Create a new empty file in the **"Repo Directory"** called `.env`. 
   * One way to do this is by right-clicking in an empty part of the "explorer" view shown above (for me, that's just below the `tsconfig.json` file, and invoking "New File".
* Edit this file in VSCode to contain a single line of text that reads as follows (replacing the `[your key]` with the key you created in step 2 (your file shouldn't have the square-brackets shown below - those are just to indicate the portion to replace):
`FAL_KEY=[your_key]`


#### Explainer
To complete this step, we need to hold a conceptual understanding of **how web frameworks are structured**, and a working understanding of something called an "environment variable" in relation to three interconnected technologies used in web development - Node.js, React, and Next.js. In very broad terms:
* [Node.js](https://nodejs.org/en) is a JavaScript runtime environment that allows JavaScript to run on a server (rather than on your browser).
* [React is](https://react.dev/) a JavaScript library for building user interfaces, primarily for single-page applications.
* [Next.js](https://nextjs.org/) is a React framework that provides additional structure and features for building React applications.


### 4. Build and Run
Still working in Visual Studio Code, complete the following steps:
* Open a Terminal in VS Code.
   * Alternatively, you can work in a CLI on your computer such as the Command Prompt or Powershell in Windows, or Terminal in MacOS)
* Ensure that you are working in the **"Repo Directory"**.
   * VS Code should take you there by default. There are different ways to navigate to directory locations depending on your OS and the CLI you choose.
* Invoke the following command. This is an NPM command that initiates a process that downloads and "installs" to the local file system all the dependencies listed in a project's package.json file. This ensures that all necessary packages and libraries are available in the project for it to run correctly.
`npm install`

If everything goes well, you should see some positive-sounding messages in the console, such as: `added 373 packages, and audited 374 packages in 39s`.

* Invoke this last command. This is an NPM command that starts the "development" server, with certain features (e.g. hot reloading and detailed error reporting) that allow developers to see and test changes in real-time.
`npm run dev`


If everything goes well, this command will continue to run until you explicitly stop it, and will "serve up" a local website that you can access in your browser. The URL for this website should be displayed in the terminal. For me, this is [`http://localhost:3000`](http://localhost:3000), but it may be different for you. When you first navigate to this URL, it may take some time to load. 

* When you're ready to stop your server, you can do so by invoking `cntl+C` and responding `Y` to the prompt. You can start it again by invoking `npm run dev`.





#### Explainer
To complete this step, we need to hold a conceptual understanding of **local development servers**, and a working understanding of interacting via something called the "command line" in a shell environment. 



# Problem Set
In this problem set, students demonstrate that they are able to implement a local version of a pre-built prototype web app. 

## Learning Objectives & Outcomes
The primary outcome of this workshop is a web app that runs locally on the student's computer, and that integrates real-time image-to-image translation with a 'whiteboard' style drawing interface. This web app has been "pre-built" by TLDraw, and posted to a repository on GitHub. 

By completing this problem set, students demonstrate competency in:
* cloning existing repositories from GitHub
* working with files and directories in Visual Studio Code
* configuring the environment variables for a Next.js app
* executing basic command line interface operations
* building and running a local Next.js app

## Deliverables
To demonstrate that they've successfully implemented the "Draw Fast" application, students are required to post an animated GIF of their use of this application.

## Guidelines
1. Implement a local version of the Draw Fast web app, as described above.
2. If you don't already have a way of capturing your screen as an animated GIF, download [LICEcap](https://www.cockos.com/licecap/) and install it.
3. With the Fast Draw app running, create an animated GIF of the composition of a sketch along with the synthetic interpretation of this sketch (as shown in the "splash image" of this assignment). 
4. Upload your animated GIF to the submission page for this problem set.

## Rubric
* 0 pts - No attempt.
* 6 pts - Deliverables are incomplete or submitted after the deadline.
* 9 pts - A complete set of deliverables submitted on time.
* 10 pts - All steps completed on time, with a super cool sketch / awesome image resulting.


# Disclosure
This tutorial was shamelessly ripped from [TLDraw's existing tutorial](https://tldraw.notion.site/Draw-Fast-help-038edf9a982847e19df078854c54c8dd). This is setting a bad example for students who might be looking to this worksheet as an example of how to prepare for their own workshops, as we expect students to be much less shameless, and to develop their own workshop content.

