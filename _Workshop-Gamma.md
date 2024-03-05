by ZHANG Yuechao & LU Cing
# Real-Time Rendering in ComfyUI

_[include a "splash image" here]_

_The authors of this workshop should remove any placeholder text (in italics), and replace this with their own content._

_NOTE: To preserve the links here on our class wiki, you can adjust the 'placeholder workshop title', but **do not rename this page**._

## Rationale & Intended Outcomes
The aim for this workshop is to create customized rendering styles with flexibility for design adjustment in real-time display, thereby optimizing the whole design process and minimizing time consuming on initial design refinements or presentations. And, with the future image training in LoRaA which will be conducted by another team. After gaining the basic concept of ComfyUI and image training in LoRa, this will give the major projects directions with this lightweight image to image generative AI and large pre-trained database. The most important is the modular nature of ComfyUI which has the flexibility to adapt a range of plug-ins to initiate further imagination and optimization, like the real-time rendering that we introduce.

Learning objectives
・Getting to know how to complete local installation on laptops.
・Gaining basic knowledge of ComfyUI intersurface.
・Gaining change the node settings and connection to achieve certain rendering styles.
・Achieving the real-time rendering between Rhino and ComfyUI. 

Techniques and Technologies
・Basic knowledge of 3D modeling softwares, like Rhino and SketchUp. Prepare a 3D model for further operation in ComfyUI.
・Online searching for mounts of images(for training in LoRa).


## Resources
Installation guidelines: https://stable-diffusion-art.com/how-to-install-comfyui/
Nodes download: https://civitai.com/

## Preparatory Steps

A. Installation guidelines steps by steps:
General guidelines: https://stable-diffusion-art.com/how-to-install-comfyui/
Local installation on Mac: https://www.youtube.com/watch?v=R4OjXE6LKXY&t=727s

B. Download essential nodes:
Main resources: https://civitai.com/
Please make sure you have installed the components below:
> 1. ControlNet
> 2. CheckPoint: ​​https://civitai.com/models/84958/architecturerealmix
> 3. LCM-LoRA

C. Plug-ins Setup
Plug-ins (rendering engine) download: https://drive.google.com/drive/folders/1ndH0BTxkEmlqjgrROVjfV3uEApUYk5nf?usp=share_link

Step 1: Zip to custom note
Step 2: Relocate the nodes file(ControlNet, CheckPoint and LCM-LoRa from google drive) to the local folders of the same names. For example, move LCM-LoRa to ComfyUI/models/lora
Step 3: Restart ComfyUI
Step 4: Drop ”实时投频工作流.json” to ComfyUI interface


## Walkthrough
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



