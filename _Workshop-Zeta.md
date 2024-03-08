by GU Mingzhou (Ming) & LIN Yibo
# Resources
- [GitHub-ComfyUI](https://github.com/comfyanonymous/ComfyUI) is the repository for ComfyUI. 
- [GitHub-ComfyUI_examples](https://github.com/comfyanonymous/ComfyUI_examples)
- [Kohya_SS](github.com/bmaltais/kohya_ss )
- [ControlNet Collection](https://huggingface.co/lllyasviel/sd_control_collection)
- [Medium: Good Token, Bad Token](https://medium.com/@yushantripleseven/good-token-bad-token-1d66891b0b0a)
- [Captain for Captioning](https://github.com/blib-la/captain)


---

# Prerequisite
## ComfyUI
Make sure you know the CPU and GPU and your operating system before proceeding to install ComfyUI. 

Detailed instructions are here: [GitHub-ComfyUI](https://github.com/comfyanonymous/ComfyUI#installing)

## Python
Install [Python 3.10.9](https://www.python.org/downloads/release/python-3109/)

## Git
Follow the [Git Installing Guide](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) to install. 

## Visual Studio
Download and install from [Visual Studio Code download page](https://code.visualstudio.com/Download)

## Kohya's GUI
[Windows installation guide](https://github.com/bmaltais/kohya_ss?tab=readme-ov-file#windows)
> For easy navigation, simply go to the folder you desire, clear the file path in the file explorer, type `cmd`, and press "enter."

[macOS and Linux installation guide](https://github.com/bmaltais/kohya_ss?tab=readme-ov-file#linux-and-macos)

You will encounter some Q&A after installing some packages; user these highlighted options if you don't know the answer: 
- This machine
- No distributed training
- NO
- NO
- NO
- [all]
- fp16

---

# LoRA Training - Kohya
*Source: [GitHub: Kohya_ss](https://github.com/bmaltais/kohya_ss)*

> This guide is mainly for Windows-based workflow. The mac workflow should be different in minor details.   

**Important**: This workshop aims to train for products(Industrial Design, Transportation Design); hence, some parameters are tuned for this purpose. If you want to train for other purposes, research and try different parameters to get the best result. 

## Prepare Training Set

Before proceeding, decide on which version of the model you would like to use. The major differences are listed in the table below. 

| Base Model     | Training Image Size | **Output Quality** | **Hardware Requirement** | **Popularity** |
| -------------- | ------------------- | ------------------ | ------------------------ | -------------- |
| **SD1.4/1.5**  | 512 x 512           | ⭐️                 | 😈                       | 🕺🕺🕺🕺       |
| **SD 2.0/2.1** | 768 x 768           | ⭐️⭐️⭐️             | 😈😈                     | 🕺🕺           |
| **SDXL**       | 1024 x 1024         | ⭐️⭐️⭐️⭐️⭐️         | 😈😈😈                   | 🕺             |

In this workshop, we will use **Stable Diffusion V1.5** to train the model for its popularity (meaning more online models to download) and low hardware requirement (gives you more time to evaluate and iterate). 

### STEP 1: Collecting
Collect photos to train LoRA. In this step, we can collect around 10-20 images of a style or character you would like to train on. 

Consider some basic principles to facilitate training: 
1. **Diversity and Representation**: Your dataset should be as diverse and representative as possible. This means including images from various domains, styles, and contexts representing different demographics. 
2. **Quality and Resolution**: High-quality and high-resolution images are crucial for training. They ensure the model learns from the best possible data, leading to better performance and output quality.
3. **Consistency**: The resolution should be consistent with your model's architecture and computational limits.

### STEP 2: Crop
As mentioned, since we are using **Stable Diffusion V1.5**, we must crop all images to **512 x 512 px**. 

Some principles to consider when cropping: 
1. **Subject and Feature Preservation**: Ensure that the cropping process does not remove critical parts of the images that contain essential features for training. The main subject or objects of interest should remain fully visible and centrally positioned if possible.
2. **Context Retention**: While focusing on the subject, try not to eliminate too much of the surrounding context, which could provide important cues for the model to learn from. Context can help in understanding the setting, interactions, and other relevant attributes.
3. **Variability**: Introduce variability in how images are cropped to help the model generalize better. This could involve varying the crop size and position. However, this variability should not compromise the visibility of important features.

### STEP 3: Tagging

#### Do I need it?
**Token+class**: Associate the subject or concept with a specific token word. There's no need to provide captions. For example, `nothing phone (1)` A good use case is to train a specific product model from different angles. Without captioning, you may be unable to change its colors and finishes. 
**Caption**: Create a text file containing captions that describe each image in the dataset. For example, `nothing phone (1) on a white background, front view, neutral lighting`. 

#### Principles:
 For generating **realistic photos**, both natural languages and tags are acceptable. However, anime outputs will heavily rely on only tags. 

**Priority**: The first few tags will have the best training results. 
**Detail**: Textures, fine details, and the subtleties of light and shadow
**Lighting**: Time of day, indoor vs. outdoor lighting, and weather conditions.

---

## Start Training
### STEP 0: Start Kohya
In the folder where you installed Kohya, double click the file `setup.bat`. When you see the terminal window that you saw during the installation, press "5" and hit enter to start the program. 

It may take a while to install packages. Just wait till it's all finished. The GUI will open in a browser window. 


### STEP 1: choose source model
Under `training` tab, choose the source model of `runwalml/stable-diffusion-v1-5` and select "save trained model as" `safetensors`

### STEP 2: Set folder paths
Press the tab that says `LoRA` and do the following to set up your folder (assuming that you already have a folder with cropped images and associated .txt tags):

1. Under the `LoRA` , `training`, navigate to `Dataset Preparation`
2. In `Dreambooth/LoRA Folder preparation`, click on the folder icon by `Training images`. This is the folder where you put the cropped images. Now specify your image folder path. Notice that the file path should NOT contain any empty spaces. 
3. In `Destination training directory`, put the folder path where you want the formatted training folders. There will be three folders in your specified path:
	1. **Image folder**: Folder where the training folders containing the images are located
	2. **Output folder**: Folder to output trained model
	3. **Logging folder**: enable logging and output TensorBoard log to this folder
4. In `Instance prompt`, put a keyword of the LoRA style you want to train on. 
5. In `Class prompt`, put `style` in it. 
6. Click `Prepare training data` and then `Copy info to Folders Tab`. 
7. Go to `Folders` tab to check if the three folders are set up correctly. 

### STEP 3: Choose a preset
Under `Parameters`, choose a preset that fits your choice of source model. 

Here we can use the iA3 Prodigy model, which generally works well for many situations. 

### STEP 4: Start training
Under tab `Training`, hit `start training`.

You should be able to see the terminal running some code. After a while, you will see some progress bars.

If you see something like "exit status 1", it may be because of several reasons. Pay attention to the prior message. 

### STEP 5: Use Tensorboard to monitor your training
Under `start training`, you can use `start tensorboard` to open a new window showing graphs that can help you monitor the training progress. 

Usually, the line of loss/epoch should show a declining trend, indicating a "good fit" of the training data. If not, there may be "unfitted" or "overfitted" situations: 

1. **Unfitted**: An unfitted model is one that has not yet learned enough from the training data. It is underfitted and performs poorly on both the training data and unseen data. This occurs when the model is too simple to capture the underlying structure of the data. In terms of machine learning, this might mean the model has high bias and low variance, leading to systematic errors because it assumes overly simplistic relationships within the data.
    
2. **Good Fit**: A model that is a good fit has learned well from the training data, capturing the underlying patterns without being influenced by noise or random fluctuations. It performs well on the training data and generalizes well to unseen data. This balance indicates that the model has the right level of complexity to understand the data's structure, with an optimal trade-off between bias and variance. A well-fitted model is the goal of machine learning training, as it provides accurate and reliable predictions.
    
3. **Overfitted**: An overfitted model has learned too much from the training data, including noise and random fluctuations that are not relevant to the underlying data structure. It performs very well on the training data but poorly on unseen data because it is too complex, capturing spurious patterns that do not generalize. In terms of machine learning, this means the model has low bias but high variance, leading to unpredictable errors on new data due to its focus on the minutiae of the training dataset rather than the broader trends.

---

## Problem set

### Learning Objectives
1. By studying, we can understand the methodology and principles of Kohya-SS for training Lora models.
2. Before training the Lora model, choose the right image to use for training and think about what kind of image would be more effective.
3. Using Kohya-SS to generate the corresponding prompt and label the dataset quickly.
4. After Lora is trained, use ComfyUI or WebUI to test the validity of the results.


### Deliverables
1. Share a screenshot of the dataset (the image folder) for training.
2. Share at least 2 Models generated from the same training process. 
3. Share a screenshot of the workflow you use the model in ComfyUI or WebUI. 