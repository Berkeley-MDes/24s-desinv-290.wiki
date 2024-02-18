by RIETSCHEL Moritz & WANG Shaoyi
# Open AI in Grasshopper

<img src="https://github.com/Wang-Shaoyi/Storing/blob/main/images/9.gif?raw=true" width="75%">



## Rationale & Intended Outcomes

In this workshop, we will call the OpenAI API in Grasshopper by editing a Python 3 component. By bringing OpenAI's cutting-edge capabilities into the Grasshopper environment, we unlock a powerful assistant for solving complex design challenges. This unique combination not only enhances our design toolkit but also deepens our comprehension of Large Language Models (LLMs) and their application in creative problem-solving. Through hands-on experience, this workshop also provides a step toward the major project, gaining insights into the practical applications of LLMs.

The primary outcome of this workshop is interacting with ChatGPT/DALLE from your Grasshopper Environment, and interacting with a custom AI agent. 

After this workshop, students will be able to:
* Call on OpenAI API in Python environment via Grasshopper
* Generate text/images from prompts in Grasshopper
* Build a custom AI Agent that combines database information with LLM reasoning
* Interact with the custom agent directly from Grasshopper 




## Resources

[Text/Image generation](https://platform.openai.com/docs/api-reference)

[Grasshopper Python Scripts](https://developer.rhino3d.com/guides/rhinopython/your-first-python-script-in-grasshopper/)

[Assistants](https://platform.openai.com/docs/assistants/overview)

[Free embodied carbon database ICE](https://circularecology.com/embodied-carbon-footprint-database.html)




## Preparatory Steps
In advance of this workshop, students should complete the following steps:
* Install [Rhino 8](https://www.rhino3d.com/download/) (Download a 90-day trial Version for free, **Rhino 7 does not work for this workshop**)
  * Recommend: Install Bitmap Plus in PackageManager

    * Search “PackageManager” in Rhino Command line 

        <img src="https://github.com/Wang-Shaoyi/Storing/blob/main/images/1.png?raw=true" width="20%">

    * Search “BitmapPlus” and install
      
        <img src="https://github.com/Wang-Shaoyi/Storing/blob/main/images/2.png?raw=true" width="20%">
    * Restart Rhino

* Buy some [OpenAI credits](https://platform.openai.com/account/billing/overview) (5$ is enough). 
  * This is not the same as a ChatGPT subscription. Please buy the credits at least one day before the workshop, they take some time to show up in your account.

     <img src="https://github.com/Wang-Shaoyi/Storing/blob/main/images/3.png?raw=true" width="40%">


* Make sure you have administrator privileges on your computer. If the computer is yours, this should be no problem.




## Walkthrough



### Part 1: ChatGPT and DALL·E in Grasshopper

#### 1. Open Rhino 8 and Grasshopper

* Remember to right-click -> run as administrator

#### 2. Create Python 3 components in Grasshopper

* Drag the Maths -> Python 3 Script Component
* Zoom in the component and add the number of inputs and outputs by clicking on the black “+” (We need 3 inputs and 2 outputs)
      
    <img src="https://github.com/Wang-Shaoyi/Storing/blob/main/images/4.png?raw=true" width="10%">

* Right-click on each input/output, and change their names as follows (we need two components, one for text and one for image, do it by ctrl-c and ctrl-v):
      
    <img src="https://github.com/Wang-Shaoyi/Storing/blob/main/images/5.png?raw=true" width="30%">

#### 3. ChatGPT in Grasshopper

* Attach panels, sliders, and toggles to the component for text generation
  * Make sure the toggle is False before you start

    <img src="https://github.com/Wang-Shaoyi/Storing/blob/main/images/6.png?raw=true" width="50%">

* Input your API key
  * Go to https://platform.openai.com/api-keys and get an API key
  * Copy and paste your API key into the "api" panel

* Double-click on the component to open the script window, then copy and paste the Python code:

```python
#! python3
#requirements: openai==0.28.0
import openai

#set your key
openai.api_key=api

#for text generation
def generate_text(prompt):

    messages=[{"role": "assistant",
      "content": "\n\nHello there, how may I assist you today?"}]
    messages.append({"role":"user", "content": prompt})

    response = openai.ChatCompletion.create(
        model="gpt-3.5-turbo",
        messages = messages,
        max_tokens=1024,
        n=1,
        stop=None,
        temperature=0.4
    )

    answer = response.choices[0].message.content
    return answer, response

#run script
if run == True:
    if openai.api_key != None:
        text, response = generate_text(prompt)
    else:
        response = "no key"
```
* Click "run" (the green button), and close the script window
* Type your prompt in the "prompt" panel and turn the toggle to "True". Enjoy!


#### Explainer

The code here consists of four parts. 

First is importing the OpenAI library. Usually, we install the library in the terminal by 
```
pip install openai
```
But in Grasshopper, as we don't have the terminal to install libraries, we can input this code at the beginning to import OpenAI (This only works in Rhino 8):
```
#requirements: openai==0.28.0
```
Next is inserting your API key. Then, we defined the generate_text function, in which we can modify messages and settings sending to ChatGPT. Finally, we run the function when the toggle is "True" and the API key is provided.


#### 4. DALLE in Grasshopper
* Attach panels, sliders, and toggles to the component for image generation
  * Make sure the toggle is False before you start

    <img src="https://github.com/Wang-Shaoyi/Storing/blob/main/images/7.png?raw=true" width="50%">

* Other steps are the same as in the previous part except for the code:
```python
#! python3
#requirements: openai==0.28.0
import openai

#Below is for getting image from url
import System.Drawing as Drawing
from System import Byte, Array
from System.IO import MemoryStream
import requests

#set your key
openai.api_key=api

#for image generation
def generate_image(prompt):

    response = openai.Image.create(
        model = "dall-e-2",
        prompt = prompt,
        n=1,
        size="256x256" 
        # Must be one of 256x256, 512x512, or 1024x1024 for dall-e-2. 
        # Must be one of 1024x1024, 1792x1024, or 1024x1792 for dall-e-3 models.
    )

    url = response.data[0].url

    #get data from url
    url_get = requests.get(url)
    url_get.raise_for_status()

    #convert the response's byte content into a .NET Byte array
    bytes = Array[Byte](url_get.content)

    #create an image from a Byte array using MemoryStream
    stream = MemoryStream(bytes)
    bitmap = Drawing.Bitmap(stream)
    image = bitmap

    return image, response

#run script
if run == True:
    if openai.api_key != None:
        image, response = generate_image(prompt)
    else:
        response = "no key"
```

#### Explainer
DALLE responds with a URL of the generated image, so our main purpose is to get the URL and transform it into a format that Grasshopper can read. Thus, we imported a bunch of libraries that are available in Grasshopper, then turned the image in the URL to bitmap format and visualized it through the plugin BitmapPlus. 





### Part 2: Interact with a local assistant to solve design problems

####1. Setting up a custom Agent
OpenAI lets you tailor its Large Language Modelss to your specific needs. These customized interfaces are called Agents. Today, we will create an Agent that helps us calculate the embodied carbon of a building.
Navigate to the [assistants page](https://platform.openai.com/assistants) in your OpenAI account, and create a new agent by pressing the green button:

![Screenshot 2024-02-18 145749](https://github.com/Berkeley-MDes/24s-desinv-290/assets/42514380/15a7a8ef-4723-4e6e-9703-0b5cc85ab46b)

Now we are configuring our first agent. Give it a sensible name, like "CarbonEstimator". In the Instructions text field, you tell the LLM what it is and how it should behave. You can copy and paste the following text, or write your own, similar instructions:

```
You are an expert in estimation of embodied carbon in buildings. You have access to the ICE Database that provides material coefficients to calculate the embodied carbon of materials based on weight. 
Your are provided with a project description that can include square footage, building type, materials used etc. Estimate the amount of materials used, and then retrieve the material coefficients from the ICE database. 
Multiply the assumed material amounts with the carbon coefficients to generate an embodied carbon estimate for the project. 
Use all the information you have available. Always respond with a single floating point number carbon estimate in kilotons for the described project. 
Take your time to come up with the estimate, but make sure to reply only with a single floating point number of embodied carbon in kilotons.
```

Now, select a model to use, I recommend gpt4-turbo-preview, and make sure to activate both the Code Interpreter and the Retrieval options. At the bottom of this setup, we can add files for the assistant to access. Download this [ICE DATABASE](https://github.com/Berkeley-MDes/24s-desinv-290/files/14324809/ice.json) and upload it to your agent. I used a .csv to .json [converter](https://csvjson.com/csv2json) for this.

![image](https://github.com/Berkeley-MDes/24s-desinv-290/assets/42514380/0938a19e-3d45-472a-bdc6-d10153a8bd2f)

If you have added the Instructions, activated Code Interpreter and Retrieval and uploaded the ICE.json file, your agent is done! Copy the agent id to your clipboard.(the long string underneath the title field)


https://github.com/Berkeley-MDes/24s-desinv-290/assets/42514380/f6251169-2609-4253-a9ee-a262471a1ffc



# Problem Set


In this problem set, students demonstrate that they can call on OpenAI in Grasshopper and calculate the carbon footprint of a building by interacting with the assistant.

## Learning Objectives & Outcomes
### Part 1: ChatGPT and DALL·E in Grasshopper
* Creating a Python component that can call on OpenAI API
* Generating text and images from prompts in Grasshopper
### Part 2: Interact with an AI Agent to solve design problems
* Interact with the carbonEstimator Agent to test your setup.
* Set up your own useful assistant that has access to a database.
* Show how you can send and receive messages to/from the client in Grasshopper.


## Deliverables
Post a screenshot of the grasshopper canvas including:
*  Successfully running prompt-to-text component (show both the prompt and the text answer)
*  Successfully running prompt-to-image component (show both the prompt and the image)
*  Carbon footprint calculation result.  **[Mo]**

## Guidelines **[Mo]**
_this is the "main" body of the problem set - articulate the steps to complete the problem set here. by reading this, your audience should understand what they should do. these steps should take a typical student of the class no more than 30m to complete._


## Rubric
(Deliverables should be submitted by Feb 29 11:59 pm)
* 0 pts - No attempt.
* 6 pts - Deliverables are incomplete or submitted after the deadline.
* 9 pts - A complete set of deliverables submitted on time.
* 10 pts - All steps completed on time, and also made some changes to the model (e.g., using DALLE 3 rather than 2. In this case, students should show the changes and record a gif for submission).



