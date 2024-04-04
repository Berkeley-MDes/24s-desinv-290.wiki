by GUO Fang & MACMURRAY Hannah
# Stable Journey

_![Splash Image](https://github.com/H3M4C/Team-Theta/blob/54797cebcb0c1e049e476ac680f0c111e3645b41/PHOTO-2024-04-02-22-05-36.jpg)_

## Rationale & Intended Outcomes
In this workshop we will explore one of the oldest GANs(Generative Adversarial Networks), CycleGAN, and show how its application today may be more relevant than ever. The concept of Generative Adversarial Networks (GANs) was first introduced by Ian Goodfellow and his colleagues in 2014. The original GAN is the foundational model in the GAN family. The original GAN framework consists of two neural networks: a generator and a discriminator. The generator's role is to produce synthetic data that mimics some true distribution of data, while the discriminator's role is to differentiate between the real data and the fake data produced by the generator. Through their adversarial process, both networks improve iteratively, with the generator aiming to produce data so convincing that the discriminator cannot differentiate it from real data.

CycleGAN was introduced by Jun-Yan Zhu, Taesung Park, Phillip Isola, and Alexei A. Efros in a paper titled "Unpaired Image-to-Image Translation using Cycle-Consistent Adversarial Networks," published in 2017. It represents a significant advancement in the field of image-to-image translation, allowing for the transformation of images from one domain to another without requiring paired training data. This is notable because earlier methods, that relied on having exact before-and-after pairs of images to train models, were not precise and consistent. CycleGAN's ability to train with independent images provides a more faithful and stable output.

CycleGAN has been widely used for various applications, such as photo enhancement, style transfer, image colorization, and even in fields outside traditional image processing, demonstrating its versatility and power as a tool for creative and analytical tasks that require understanding and manipulating complex visual data.

In our workshop we propose to take this process and introduce it into the world of architects through Rhino 7 and Grasshopper. By importing these trained data into Rhino the user can iterate facade (or any other trained set) layouts or arrangements and create images in a defined (trained) style. This way the designer can see what kind of facade design might prevail over others. Furthermore, one could take this image and create a 3D map of that facade for further exploration.

Unlike the volatility, and sometimes ad hoc, results from image generating engines, such as Mid Journey or DALL-E, the integration of Cycle GAN onto one's own environment and the bespoke training process results in very stable and controllable outputs. This method can tailor results to a client's requests, a style exploration, and much more.


## Resources
1. For more information on the original papers of PIX2PIX and CycleGAN please go to https://github.com/phillipi/pix2pix
2. If you want to learn more about TensorFlow, here is the official introductory documentation for TensorFlow : https://github.com/tensorflow/tensorflow
3. To try more facade training set used in this workshop please look here : http://efrosgans.eecs.berkeley.edu/pix2pix/datasets/
4. How to create TFRecord format files, please refer to this guide.-
https://keras.io/examples/keras_recipes/creating_tfrecords/
5. If you're interested in deep learning for style transfer and looking to explore updated models for style transfer, here are some possible options : https://github.com/dunbar12138/pix2pix3D or https://github.com/NVIDIA/pix2pixHD


## Preparatory Steps
In order to follow our workshop you will need to do the following :

<img src="https://github.com/H3M4C/Team-Theta/blob/57bd2375c732f0330c44dcb2ef5c66c3ab353d54/google-drive-icon-2048x2048-j5sa1hcp.png" width="5%">


1 - Make sure you have your **Google Drive** ready. Create the required folders in Google Drive.
Create the required folders in Google Drive, first create a folder called 
"workshop", then create six folders under "workshop", then create six folders within "workshop".
<img src="https://github.com/H3M4C/Team-Theta/blob/c7a297ff5fd0fed004889d18f39b8d2275240002/5.png" width="100%">

<img src="https://github.com/H3M4C/Team-Theta/blob/785e1dd807765f207c9124db9df4220d8259bcf3/Anaconda-Horizontal-Full-Color-2x.jpg" width="20%">

2 - Install and sign up for **Anaconda**, please download it here : https://www.anaconda.com/download

<img src="https://github.com/H3M4C/Team-Theta/blob/f6d2acfa2324147acd155e23e9e2392f86a17f4c/Rhino-Workshop-Graphic.png" width="20%">

3 - You will need Rhino 7 and Grasshopper. Download the necessary Grasshopper plugins. Just download the latest version, and drop all files (DO NOT COPY THE FOLDERS) into the Grasshopper's components folder (open Grasshopper > File > Special Folders > Components Folder), then restart Rhino. You will need : 

<img src="https://github.com/H3M4C/Team-Theta/blob/1ef683ff011598671900553c2605a81163f3688d/pythonlogo-512.png" width="5%">

- GH CPython : https://www.food4rhino.com/en/app/ghcpython

- Bitmap : https://www.food4rhino.com/en/app/bitmap

- Numericai Image Utility : https://www.food4rhino.com/en/app/numerical-image-utility#downloads_list

- Frogh : https://www.food4rhino.com/en/app/frogh

4 - Download the Grasshopper and Rhino files that will be used in the class : 

<img src="https://github.com/H3M4C/Team-Theta/blob/bff20cc5d5e324703d438680ccdd33ff77a23dc4/images.png" width="10%">

5 - **Co.Lab** - we should all have it but if you don't please go here : https://colab.research.google.com

## Walkthrough

### Train your CycleGAN model in Colab :

1 - Open the Colab link : https://colab.research.google.com/drive/1O_Cpp-2jLgBR7qhfDIJITkpU2604UHi7?usp=drive_link

2 - Select the runtime mode as GPU as shown in the image.
 
<img src="https://github.com/H3M4C/Team-Theta/blob/cf06afc2c9e70bbd7f5ba6ce481d45e14aec694e/Walkthrough-5.png" width="50%">

3 - Please place the provided label.tfrec file into Google Drive--workshop--train_input, and put the provided facade.tfrec file into Google Drive--workshop--train_output. Then, run each line sequentially, allow Colab to link to your Google Drive.

4 - Continue running until the code line shown in the image below. The model will start training, and you can observe the 
results of each iteration.

<img src="https://github.com/H3M4C/Team-Theta/blob/cf06afc2c9e70bbd7f5ba6ce481d45e14aec694e/Walkthrough-1.png" width="100%">

5 - Save the model to Google Drive. Please click on the following modules in sequence.
<img src="https://github.com/H3M4C/Team-Theta/blob/cf06afc2c9e70bbd7f5ba6ce481d45e14aec694e/Walkthrough-2.png" width="100%">

### Create our first virtual environment :

1 - Find the Anaconda Prompt.Enter the following command: conda create -n workshop python==3.10.12
<img src="https://github.com/H3M4C/Team-Theta/blob/cf06afc2c9e70bbd7f5ba6ce481d45e14aec694e/2.png" width="100%">

"workshop" is the name of your environment, you can choose any name you like, but please keep it consistent in the following commands.
2 - Activate the environment we just created. Enter the following command: conda activate workshop 
<img src="https://github.com/H3M4C/Team-Theta/blob/cf06afc2c9e70bbd7f5ba6ce481d45e14aec694e/3.png" width="100%">

3 - Download the requirement.txt and place it where you can easily find it. Enter the following command: cd path("path" is the folder where you just placed the requirement.txt file)
<img src="https://github.com/H3M4C/Team-Theta/blob/cf06afc2c9e70bbd7f5ba6ce481d45e14aec694e/4.png" width="100%">

4 - We install the libraries required for calling models in Grasshopper on our environment. Enter the following command: pip install -r requirements.txt

### Invoke a virtual environment in Grasshopper :

1 - Open the shared Rhino and Grasshopper files, left-click on the blue part at the bottom left of GH_CPython, click "Browse".

<img src="https://github.com/H3M4C/Team-Theta/blob/cf06afc2c9e70bbd7f5ba6ce481d45e14aec694e/Walkthrough-3.png" width="100%">

2 - Select the Anaconda folder, open the "envs" folder, select "python", and click "apply". If the Anaconda folder cannot be found, right-click on Anaconda and select "Open file location".
<img src="https://github.com/H3M4C/Team-Theta/blob/cf06afc2c9e70bbd7f5ba6ce481d45e14aec694e/Walkthrough-4.png" width="100%">
Now, you can use Python inside Grasshopper without restrictions from Rhino, and call external libraries such as numpy.

### Invoke our trained model and adjust the relevant paths :
First, download our final model saved in Google Drive. You can also use the [pre-trained](https://drive.google.com/drive/folders/1mNqESkNGkFrL9tFgwVP1hurHyIhhT__7?usp=share_link) model provided by the course. Create the following three folders in your preferred location and place the entire folder of the trained model into the model folder.

<img src="https://github.com/H3M4C/Team-Theta/blob/cf06afc2c9e70bbd7f5ba6ce481d45e14aec694e/Walkthrough-6.png" width="50%">
<img src="https://github.com/H3M4C/Team-Theta/blob/cf06afc2c9e70bbd7f5ba6ce481d45e14aec694e/Walkthrough-7.png" width="80%">

Please enter the path of the screenshot folder you just created in the panel shown in the figure below.

<img src="https://github.com/H3M4C/Team-Theta/blob/cf06afc2c9e70bbd7f5ba6ce481d45e14aec694e/Walkthrough-8.png" width="100%">

Please double-click on GH_CPython and change the three paths to point to the three folders you just created. Please keep the trailing slash in the paths.

<img src="https://github.com/H3M4C/Team-Theta/blob/cf06afc2c9e70bbd7f5ba6ce481d45e14aec694e/Walkthrough-9.png" width="100%">
<img src="https://github.com/H3M4C/Team-Theta/blob/cf06afc2c9e70bbd7f5ba6ce481d45e14aec694e/Walkthrough-10.png" width="100%">

### Generate image :

We can finally invoke our trained model. Please first click on the button located above, then click the button in front of GH_CPython. This will take a few seconds. If successful, you will see the generated image in the Result window. You can also move elements in the top view window and repeat the above process to get different facades.

<img src="https://github.com/H3M4C/Team-Theta/blob/cf06afc2c9e70bbd7f5ba6ce481d45e14aec694e/Walkthrough-11.png" width="80%">
<img src="https://github.com/H3M4C/Team-Theta/blob/cf06afc2c9e70bbd7f5ba6ce481d45e14aec694e/Walkthrough-12.png" width="80%">

### Potential subsequent workflows based on this model :

What can we do with it? 
Based on this image, we can generate a reference model. The workshop demonstrates only a simple usage, but you can explore more possibilities. Right-click on the part circled in red in the image, click on "image", select the image generated in your folder, and you can create a simple mesh based on this image.

<img src="https://github.com/H3M4C/Team-Theta/blob/cf06afc2c9e70bbd7f5ba6ce481d45e14aec694e/Walkthrough-13.png" width="100%">


## Problem Set
Students will learn by doing here. Replicating the process above allows the student to read and absorb the steps to get from CycleGAN training to a tailored and stable image creation space in Rhino.
## Learning Objectives & Outcomes
How to use Cycle GAN to style translation and how to put the model after training into grasshopper. This Workshop highlights the importance of stable and predictable outcomes and the power of customisation, specially in architecture.

## Deliverables

Due by April 13th 2024 11:59PM

1. A screenshot of a successful generated image.
2. Test at least **one** reference model from the image above.
3. Write a paragraph explaining the process and pros and cons of what you have been through.

## Guidelines
This problem set consists of replicating the steps covered in the workshop by following the instructions above in the Walkthrough. Ultimately you should be able to generate images and 3d mapping models in Rhino by using the Grasshopper files provided.

Generate images from prompts in Grasshopper.
Take a screenshot of the two components with the inputs and outputs on the same canvas.

## Rubric
Deliverables should be submitted by April 13th 2024 by 11:59 pm
Projects will be evaluated based on completeness, creativity, design, and technical implementation and graded as follows: 

- 0/10 what? you forgot? no way!
- 6/10 represents work that meets the minimum requirements on time
- 8/10 shows good work that goes beyond minimum requirements and is delivered on time, but know you can do more...
- 10/10 is reserved for exceptional work that exceeds expectations in creativity and technical prowess and we know you are clearly showing off!

