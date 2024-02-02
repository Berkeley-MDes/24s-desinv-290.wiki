by Kyle Steinfeld
# Running Stable Diffusion via AUTOMATIC1111 on Google Colab

<img width="907" alt="Screenshot 2024-02-01 200532" src="https://github.com/Berkeley-MDes/24s-desinv-290/assets/2659599/ed3fab9e-ef45-47f6-af45-5b128128dd9a">


## Rationale & Intended Outcomes
In this workshop, 

The primary outcome of this workshop is **the AUTOMATIC1111 interface to Stable Diffusion running on Google Colab**. Using this interface, you will be able to perform text-to-image, image-to-image, and be well-positioned to experiment with other image generation tasks such as LoRA, Textual Inversion, and guided generations using ControlNet.

After completing this workshop, students should understand:
* The basic mechanics of using a Colab Notebook
* How to connect a Colab Notebook to Google Drive
* The basic outlines of what Stable Diffusion needs to operate
* The relationship between AUTOMATIC111 and Stable Diffusion
* The fundamental interface elements of AUTOMATIC111 
* Something about how AUTOMATIC111 handles files on Google Drive
* How to perform text-to-image and image-to-image tasks using AUTOMATIC111 

**NOTE:** *Running AUTOMATIC111 on Google Colab requires a 'Colab Pro' account. Sadly, campus does not allow us to pay for Colab Pro using our berkeley.edu Google accounts. As such, to follow along with this tutorial, you must 1) use a non-berkeley Google account (such as your personal gmail) and 2) sign up for Colab Pro (using the link in the "resources" section below) using this account. I suggest making the minimal purchase of $10 worth of credits.*

## Resources
* The **[AUTOMATIC1111.ipynb](https://colab.research.google.com/drive/1DmqFxHIgwGDDrmMXsjghlXGGy8-_LK83?usp=drive_link) notebook**, which contains most of the instruction for this workshop.
* The [Google Colab Pro Signup Page](https://colab.research.google.com/signup) - be sure to use a non-berkeley email for this.
* The [Stable Diffusion Art Guide to AUTOMATIC1111](https://stable-diffusion-art.com/automatic1111-colab/)
* For those that are interested in running AUTOMATIC1111 on their local GPU, see the following guides:
  * The [Stable Diffusion Art Guide to running AUTOMATIC1111 on Windows](https://stable-diffusion-art.com/install-windows/) 
  * The [Stable Diffusion Art Guide to running AUTOMATIC1111 on Mac](https://stable-diffusion-art.com/install-mac/)
  * There are a number of setup guides available on the [AUTOMATIC1111 GitHub Wiki](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki)
* For a complete tour of the features of AUTOMATIC1111, see the [Feature Showcase Page](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features)

## Preparatory Steps
In advance of this workshop, students should complete the following steps:
* Signup for Google Colab Pro (I recommend the pay-as-you-go model, and making a one-time purchase of $10) using the link above.
* Make a copy of the AUTOMATIC1111.ipynb notebook linked above, and store this somewhere reasonable on your personal Google Drive.



## Walkthrough

**this is a stub. return here for a full walkthrough**
**in class, we will use the Colab Notebook for our walkthrough**

<img src="https://github.com/Berkeley-MDes/24s-desinv-290/assets/2659599/88400794-7e13-4e2a-acc6-ea0992ed68f2" width="75%">


* If you're using SDXL, don't forget to change the resolution to 1024x1024.
* To avoid using compute credits unnecessarily, don't forget to shut down your cloud computer in Google Colab by going to the menu, and selecting Runtime->Disconnect and Delete Runtime.


# Problem Set
In this problem set, students demonstrate that they are able to successfully run AUTOMATIC1111. 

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
1. Set up and run Stable Diffusion via AUTOMATIC1111 on Google Colab, as described above.
2. Find your favorite photo of yourself - perhaps something from your LinkedIn Profile or similar.
3. With AUTOMATIC1111 running, create a 'synthetic headshot' of yourself suitable to be used as your avatar on GitHub. To make this, perform an image-to-image translation of the existing photo of yourself, and combine this with a prompt of your choosing. 
4. Upload your synthetic headshot to the submission page for this problem set.

## Rubric
* 0 pts - No attempt.
* 6 pts - Deliverables are incomplete or submitted after the deadline.
* 9 pts - A complete set of deliverables submitted on time.
* 10 pts - All steps completed on time. Rather than uploading the resulting image, upload a GIF animation that demonstrates that ControlNet was used to guide the generation of the 'synthetic headshot' image. This will require not only use of the AUTOMATIC1111 interface, but also a change to the Colab Notebook setup.



