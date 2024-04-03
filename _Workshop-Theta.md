by GUO Fang & MACMURRAY Hannah
# Stable Journey

_![Splash Image](https://github.com/H3M4C/Team-Theta/blob/54797cebcb0c1e049e476ac680f0c111e3645b41/PHOTO-2024-04-02-22-05-36.jpg)_

_The authors of this workshop should remove any placeholder text (in italics), and replace this with their own content._

_NOTE: To preserve the links here on our class wiki, you can adjust the 'placeholder workshop title', but **do not rename this page**._

## Rationale & Intended Outcomes
In this workshop we will explore one of the oldest GANs(Generative Adversarial Networks), CycleGAN, and show how its application today may be more relevant than ever. The concept of Generative Adversarial Networks (GANs) was first introduced by Ian Goodfellow and his colleagues in 2014. The original GAN is the foundational model in the GAN family. The original GAN framework consists of two neural networks: a generator and a discriminator. The generator's role is to produce synthetic data that mimics some true distribution of data, while the discriminator's role is to differentiate between the real data and the fake data produced by the generator. Through their adversarial process, both networks improve iteratively, with the generator aiming to produce data so convincing that the discriminator cannot differentiate it from real data.

CycleGAN was introduced by Jun-Yan Zhu, Taesung Park, Phillip Isola, and Alexei A. Efros in a paper titled "Unpaired Image-to-Image Translation using Cycle-Consistent Adversarial Networks," published in 2017. It represents a significant advancement in the field of image-to-image translation, allowing for the transformation of images from one domain to another without requiring paired training data. This is notable because earlier methods, that relied on having exact before-and-after pairs of images to train models, were not precise and consistent. CycleGAN's ability to train with independent images provides a more faithful and stable output.

CycleGAN has been widely used for various applications, such as photo enhancement, style transfer, image colorization, and even in fields outside traditional image processing, demonstrating its versatility and power as a tool for creative and analytical tasks that require understanding and manipulating complex visual data.

In our workshop we propose to take this process and introduce it into the world of architects through Rhino 7 and Grasshopper. By importing these trained data into Rhino the user can iterate facade (or any other trained set) layouts or arrangements and create images in a defined (trained) style. This way the designer can see what kind of facade design might prevail over others. Furthermore, one could take this image and create a 3D map of that facade for further exploration.

Unlike the volatility and sometimes ad hoc result from other image generating engines, such as Mid Journey or DALL-E, the integration of Cycle GAN onto one's own environment and the bespoke training process results in very stable and controllable outputs. This method can tailor results to a client's requests, a style exploration, and much more.


## Resources
1. For more information on the original papers of PIX2PIX and CycleGAN please go to https://github.com/phillipi/pix2pix
2. If you want to learn more about TensorFlow, here is the official introductory documentation for TensorFlow : https://github.com/tensorflow/tensorflow
3. To try more facade training set used in this workshop please look here : http://efrosgans.eecs.berkeley.edu/pix2pix/datasets/
4. How to create TFRecord format files, please refer to this guide.-
https://keras.io/examples/keras_recipes/creating_tfrecords/
5. If you're interested in deep learning for style transfer and looking to explore updated models for style transfer, here are some possible options : https://github.com/dunbar12138/pix2pix3D or https://github.com/NVIDIA/pix2pixHD


## Preparatory Steps
In order to follow our workshop you will need the following :

<img src="https://github.com/H3M4C/Team-Theta/blob/bff20cc5d5e324703d438680ccdd33ff77a23dc4/images.png" width="10%">

1 - **Co.Lab** - we should all have it but if you don't please go here : https://colab.research.google.com

<img src="https://github.com/H3M4C/Team-Theta/blob/785e1dd807765f207c9124db9df4220d8259bcf3/Anaconda-Horizontal-Full-Color-2x.jpg" width="20%">

2 - Install and sign up for **Anaconda**, please download it here : https://www.anaconda.com/download

<img src="https://github.com/H3M4C/Team-Theta/blob/57bd2375c732f0330c44dcb2ef5c66c3ab353d54/google-drive-icon-2048x2048-j5sa1hcp.png" width="5%">

3 - Make sure you have your **Google Drive** ready

<img src="https://github.com/H3M4C/Team-Theta/blob/1ef683ff011598671900553c2605a81163f3688d/pythonlogo-512.png" width="5%">

4. Download GH CPython : https://www.food4rhino.com/en/app/ghcpython

5. Download Pro GH :  

<img src="https://github.com/H3M4C/Team-Theta/blob/bff20cc5d5e324703d438680ccdd33ff77a23dc4/bitmappluslogo.png" width="5%">

6. Download and install Bitmap : https://www.food4rhino.com/en/app/bitmap

<img src="https://github.com/H3M4C/Team-Theta/blob/f6d2acfa2324147acd155e23e9e2392f86a17f4c/Rhino-Workshop-Graphic.png" width="20%">

7. You will also need Rhino 7 with Grasshopper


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



