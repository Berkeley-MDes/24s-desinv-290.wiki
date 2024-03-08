by ZHANG Yuechao & LU Cing
# Real-Time Rendering in ComfyUI

![截圖 2024-03-07 下午5 07 24](https://github.com/Berkeley-MDes/24s-desinv-290/assets/157779639/53367fd1-5d86-4bc5-9648-23de2562eea2)


_The authors of this workshop should remove any placeholder text (in italics), and replace this with their own content._

_NOTE: To preserve the links here on our class wiki, you can adjust the 'placeholder workshop title', but **do not rename this page**._

## Rationale & Intended Outcomes
The aim for this workshop is to create customized rendering styles with flexibility for design adjustment in real-time display, thereby optimizing the whole design process and minimizing time consuming on initial design refinements or presentations. And, with the future image training in LoRaA which will be conducted by another team. After gaining the basic concept of ComfyUI and image training in LoRa, this will give the major projects directions with this lightweight image to image generative AI and large pre-trained database. The most important is the modular nature of ComfyUI which has the flexibility to adapt a range of plug-ins to initiate further imagination and optimization, like the real-time rendering that we introduce.

Techniques and Technologies:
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
![截圖 2024-03-07 下午5 06 08](https://github.com/Berkeley-MDes/24s-desinv-290/assets/157779639/662bfe1d-61d4-4bce-a030-c4f9bf3511a0)
2. Drag the “Real time screen projection workflow”json file from “AI generative_render engine” file folder to ComfyUI workspace.
![截圖 2024-03-07 下午5 06 18](https://github.com/Berkeley-MDes/24s-desinv-290/assets/157779639/fc681b0a-f38b-4f7d-9db6-8105e97bcf04)
3. Choose the models (Checkpoint, ControlNet, LoRA) you like.
![截圖 2024-03-07 下午5 06 27](https://github.com/Berkeley-MDes/24s-desinv-290/assets/157779639/19390e95-0284-4359-a449-02caea70a3eb)

Part 2. Real-time rendering
1. Open your 3D or 2D work you want to make a rendering.
2. Share screen and set area.
![截圖 2024-03-07 下午5 06 36](https://github.com/Berkeley-MDes/24s-desinv-290/assets/157779639/96ee6fc6-53f0-49af-a245-1ff570a3e67e)
![截圖 2024-03-07 下午5 06 44](https://github.com/Berkeley-MDes/24s-desinv-290/assets/157779639/1de15032-19b4-48b1-97a6-7e412a218ea3)
3. Write a prompt.
![截圖 2024-03-07 下午5 06 53](https://github.com/Berkeley-MDes/24s-desinv-290/assets/157779639/c189b821-7cf3-4774-a3d2-a5b38d01a559)
4. Live run and queue prompts.
![截圖 2024-03-07 下午5 07 01](https://github.com/Berkeley-MDes/24s-desinv-290/assets/157779639/80e1504f-984a-4217-95a8-cc0e89373aae)
5. Render your work quickly and happily.
![截圖 2024-03-07 下午5 07 12](https://github.com/Berkeley-MDes/24s-desinv-290/assets/157779639/b59ef35a-3c11-4a86-ab39-d71f60183962)
![截圖 2024-03-07 下午5 07 24](https://github.com/Berkeley-MDes/24s-desinv-290/assets/157779639/a22adfdc-5649-411c-b788-f9c7ca53af58)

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




