by LEEM Yoojin & KIM Rayoung (Ray)
# Create your LoRA model without coding

_[include a "splash image" here]_

_The authors of this workshop should remove any placeholder text (in italics), and replace this with their own content._

_NOTE: To preserve the links here on our class wiki, you can adjust the 'placeholder workshop title', but **do not rename this page**._

## Rationale & Intended Outcomes
What if there is an AI that could learn to create designs in any style we want?
In this workshop, we will create a LoRA model easily without coding. By using a LoRA model, we are going to generate architecture images that is resembling a style of our dataset. Building our own LoRA model helps us create images or graphics in their unique style by reducing the burden of repetitive and labor-intensive tasks. Through this experience, we can get a better understanding of what is happening behind the image-generation tool and how it works.

After this workshop, we will be able to:

* Understand the role of Huggingface and Ngrok used for LoRA training
* Build LoRA model with a specific style in Colab
* Apply LoRA model to Stable diffusion
* Generate images using LoRA model



## Resources
* [Colab](https://colab.research.google.com/github/huggingface/autotrain-advanced/blob/main/colabs/AutoTrain.ipynb)
(I would recommend to subscribe Colab Pro to reduce training time, offering faster GPUs and more memory!)

* [Fooocus](https://colab.research.google.com/github/lllyasviel/Fooocus/blob/main/fooocus_colab.ipynb)

* [huggingface](https://huggingface.co/settings/tokens)

* [ngrok](https://dashboard.ngrok.com/get-started/your-authtoken)


## Preparatory Steps
In advance of this workshop, we should complete the following steps:

* Get token from [Hugging Face](https://huggingface.co/)
> sign up | sign in

![image](https://github.com/Berkeley-MDes/24s-desinv-290/assets/124556282/16e64cfc-f262-43a8-a1d3-f607822137cf)

> get token

![image](https://github.com/Berkeley-MDes/24s-desinv-290/assets/124556282/b0bf41a2-e337-495c-b0ca-2a8969bc9d28)

* Get token from [Ngrok](https://ngrok.com/)
> Sign up | Sign in

![image](https://github.com/Berkeley-MDes/24s-desinv-290/assets/124556282/5ff37db3-4d56-4aa8-83f4-48a5d652dc87)

> get token

![image](https://github.com/Berkeley-MDes/24s-desinv-290/assets/124556282/7e086813-90bc-49da-9ecc-b7d1a192a073)


## Walkthrough

### [Phase 01 _ Training LoRA]

### 1. Open colab

* [Auto train LoRA model](https://colab.research.google.com/github/huggingface/autotrain-advanced/blob/main/colabs/AutoTrain.ipynb)
![01](https://github.com/Berkeley-MDes/24s-desinv-290/assets/124556282/0efd00e0-c0a2-4799-9583-ae781af8629a)

### 2. Get tokens from Huggingface and Ngrok and then copy tokens

* [huggingface](https://huggingface.co/settings/tokens)
![02](https://github.com/Berkeley-MDes/24s-desinv-290/assets/124556282/37017b99-a5a3-4eb5-adfd-ecbf13267c5f)

* [ngrok](https://dashboard.ngrok.com/get-started/your-authtoken)
![03](https://github.com/Berkeley-MDes/24s-desinv-290/assets/124556282/e518de50-5d13-4ceb-9334-67c8d06ad4fe)

### 3. Run code with tokens to make your LoRA model
![05](https://github.com/Berkeley-MDes/24s-desinv-290/assets/124556282/774759f4-7697-4722-a985-718edb9e068b)

### 4. Enter your specific prompt to trigger LoRA  model in stable diffusion and upload training files

![07](https://github.com/Berkeley-MDes/24s-desinv-290/assets/124556282/38090a76-2182-4b7e-8cee-010c280c1c8d)
![08](https://github.com/Berkeley-MDes/24s-desinv-290/assets/124556282/dec1addf-4261-4db8-b3a9-f2e3267a969b)
![09](https://github.com/Berkeley-MDes/24s-desinv-290/assets/124556282/9d05e06e-7893-478f-8189-b307156e6cd7)
![10](https://github.com/Berkeley-MDes/24s-desinv-290/assets/124556282/763663ed-76ba-49df-ab25-bd3d429c89b3)
![12](https://github.com/Berkeley-MDes/24s-desinv-290/assets/124556282/b599ee08-55ec-434f-ba0d-cd4345ea3c36)
![13](https://github.com/Berkeley-MDes/24s-desinv-290/assets/124556282/49e08a93-8c52-4f3e-baae-a3a755d6319a)


### 5. When it’s done, download the LoRA Model to your local computer
![01](https://github.com/Berkeley-MDes/24s-desinv-290/assets/124556282/71ef3c51-c2c6-4b01-873f-102c74aca069)


### [Phase 02 _ Applying LoRA Model in Stable diffusion]

### 6. Run Fooocus

* [Fooocus](https://colab.research.google.com/github/lllyasviel/Fooocus/blob/main/fooocus_colab.ipynb)

### 7. Put LoRA you created, and click url
![02](https://github.com/Berkeley-MDes/24s-desinv-290/assets/124556282/da96098e-eb2a-40f0-b825-39d56f25e59d)
![03](https://github.com/Berkeley-MDes/24s-desinv-290/assets/124556282/0aeba6a3-4e3e-47b5-90b9-49a385fcdae1)

### 8. Change model into LoRA you made
![04](https://github.com/Berkeley-MDes/24s-desinv-290/assets/124556282/ec875e37-4cc0-4aac-8c66-2f12e8114350)
![05](https://github.com/Berkeley-MDes/24s-desinv-290/assets/124556282/cf8e8506-e7ee-4027-a5b9-c1ab76e9458f)

### 9. Type ‘trigger prompt’ with other words you want to generate
![06](https://github.com/Berkeley-MDes/24s-desinv-290/assets/124556282/9a04fff8-58c0-4704-b585-285d68139cce)


### 10. Generate images with text/image





# Problem Set
_write a brief (1-2 sentence) overview of your problem set here._

## Learning Objectives & Outcomes
_enumerate the learning objectives for the problem set here. by reading this, your audience should understand what you're hoping they take away from the exercise._

## Deliverables
_enumerate the concrete deliverables for the problem set here. by reading this, your audience should understand what they'll make/do, and what they'll turn in._

## Guidelines
_this is the "main" body of the problem set - articulate the steps to complete the problem set here. by reading this, your audience should understand what they should do. these steps should take a typical student of the class no more than 30m to complete._

## Rubric

* 10pt : final deliverable is made by own collected data and made a new version of LoRA

* 9pt : All steps completed on time using their own input images

* 7pt : The Deliverable is uncomplete and submitted over deadline

* 0pt : No attempt



