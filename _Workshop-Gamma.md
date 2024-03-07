by ZHANG Yuechao & LU Cing
# Real-Time Rendering in ComfyUI

_[include a "splash image" here]_

_The authors of this workshop should remove any placeholder text (in italics), and replace this with their own content._

_NOTE: To preserve the links here on our class wiki, you can adjust the 'placeholder workshop title', but **do not rename this page**._

## Rationale & Intended Outcomes
The aim for this workshop is to create customized rendering styles with flexibility for design adjustment in real-time display, thereby optimizing the whole design process and minimizing time consuming on initial design refinements or presentations. And, with the future image training in LoRaA which will be conducted by another team. After gaining the basic concept of ComfyUI and image training in LoRa, this will give the major projects directions with this lightweight image to image generative AI and large pre-trained database. The most important is the modular nature of ComfyUI which has the flexibility to adapt a range of plug-ins to initiate further imagination and optimization, like the real-time rendering that we introduce.

Techniques and Technologies
* Basic knowledge of 3D modeling softwares, like Rhino and SketchUp. Prepare a 3D model for further operation in ComfyUI.
* Online searching for mounts of images(for training in LoRa).

## Resources
* Installation guidelines: https://stable-diffusion-art.com/how-to-install-comfyui/
* Nodes download: https://civitai.com/

## Preparatory Steps
1. Installation guidelines steps by steps
* General guidelines: https://stable-diffusion-art.com/how-to-install-comfyui/
* Local installation on Mac: https://www.youtube.com/watch?v=R4OjXE6LKXY&t=727s

2. Download essential nodes
Main resources: https://civitai.com/
Please make sure you have installed the components below:
* ControlNet
* CheckPoint: ​​https://civitai.com/models/84958/architecturerealmix
* LCM-LoRA

3. Plug-ins Setup
Plug-ins (rendering engine) download: https://drive.google.com/drive/folders/1ndH0BTxkEmlqjgrROVjfV3uEApUYk5nf?usp=share_link
Step 1: Zip to custom note
Step 2: Relocate the nodes file(ControlNet, CheckPoint and LCM-LoRa from google drive) to the local folders of the same names. For example, move LCM-LoRa to ComfyUI/models/lora
Step 3: Restart ComfyUI
Step 4: Drop ”实时投频工作流.json” to ComfyUI interface


## Walkthrough
Part 1. Nodes settings
1. Open the ComfyUI, create a new workflow and rename it.
![IMG_3562](https://github.com/Berkeley-MDes/24s-desinv-290/assets/157779639/c0c4ee9c-935c-487e-9288-8595069a6c32)
2. Drag the “Real time screen projection workflow”json file from “AI generative_render engine” file folder to ComfyUI workspace.

3. Choose the models (checkpoint, controlnet, lora) you like.
![IMG_3562](https://github.com/Berkeley-MDes/24s-desinv-290/assets/157779639/bac1b409-bcf6-4b2e-b634-b4d2b989e0fb)

Part 2. Real-time rendering
1. Open your 3D or 2D work you want to make a rendering.
![image](https://github.com/Berkeley-MDes/24s-desinv-290/assets/157779639/7651720a-ba0e-444f-a79a-199851fc44a7)
2. Share screen and set area.
3. Write a prompt.
4. Live run and queue prompts.
5. Render your work quickly and happily.

# Problem Set
* Complete ComfyUI Installation.
* Complete plug-ins Installation.
* Complete models (checkpoint, controlnet, lora …) Installation.
* Capable of changing the node settings to have customized renderings from 3D modeling softwares.
* Real-time image(Photoshops, 3D modeling) to image(customized rendering).


## Learning Objectives & Outcomes
* Getting to know how to complete local installation on laptops.
* Gaining basic knowledge of ComfyUI intersurface.
* Gaining change the node settings and connection to achieve certain rendering styles.
* Achieving the real-time rendering between Rhino and ComfyUI. 


## Deliverables
* A customized rendering image
* GIF to show  the real-time rendering by turning the 3D models around in different perspectives.


## Guidelines
_this is the "main" body of the problem set - articulate the steps to complete the problem set here. by reading this, your audience should understand what they should do. these steps should take a typical student of the class no more than 30m to complete._


## Rubric
* 0 pts - No attempt.
* 6 pts - Deliverables are incomplete or submitted after the deadline.
* 9 pts - A complete set of deliverables submitted on time.
* 10 pts - All steps completed on time, and also made some adjustment of nodes or images training.




