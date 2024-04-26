by Mike Ren & Ada Fang
# Use Dall-E API in Grasshopper


![0419242](https://github.com/Berkeley-MDes/24s-desinv-290/assets/157838810/16cd22e2-066b-480c-ab49-677d59766adc)




## Rationale & Intended Outcomes
In this workshop, we will delve into the inner workings of DALL-E and explore how to integrate and utilize the DALL-E API within Grasshopper. We will build the DALLE-E API on the Grasshopper interface through C-sharp component. By the end of this session, you will have the skills to generate images directly from Grasshopper by setting up this powerful tool.


## Resources
#### 1. This workshop is inspired by the Parametric Camp:

https://github.com/ParametricCamp/TutorialFiles/tree/master/Fun_With_AI. 

#### 2. There is also a video helping you to go through the process step by step.

https://www.youtube.com/watch?v=4--aplOBPIE


## Preparatory Steps

#### 1. Make sure you are using Rhino 8 

https://www.rhino3d.com/download/

#### 2. Install the two Grasshopper plug-ins: Firefly and jSwan

Firefly: https://github.com/ParametricCamp/TutorialFiles/tree/master/Fun_With_AI/grasshopper

jSwan: https://www.food4rhino.com/en/app/jswan

#### 3. Create a new OPEN API key and make sure add some credit. 

https://platform.openai.com/api-keys

#### 4.  Store your OPEN API key as a .env variables


#### My Laptop > right click > Properties 

![1713547089271(1)](https://github.com/Berkeley-MDes/24s-desinv-290/assets/157838810/188fd21a-0457-4dc0-8a4f-b9bfe0ec48ef)



#### Advanced system setting > Environmental variables > User variables for your laptop > New

![environmental variables](https://github.com/Berkeley-MDes/24s-desinv-290/assets/157838810/7e56e677-42d5-4ce2-b4de-11d8228ba9e1)




## Walkthrough

The whole process would happens in the interface of Grasshopper.

### 1. Start with a C# Script Component that could call your API key

#### Add three inputs and name them  "url", "bearerToken", "body" 

#### Right click every input and go to "Type Hint" > select "string"

#### Make it two outputs which are "out" and "response".


### 2. Embedded codes to allow the C# Script Component to send the request

#### Add specific coding to the C# script which allows you to send the request to OPEN AI

    {
    if (url == null) return;

    var data = Encoding.ASCII.GetBytes(body);

    var request = (HttpWebRequest) WebRequest.Create(url);
    request.Method = "POST";
    request.ContentType = "application/json";
    request.ContentLength = body.Length;

    // If required by the server, set the credentials.
    if (bearerToken.Length > 0)
    {
      System.Net.ServicePointManager.Expect100Continue = true;
      System.Net.ServicePointManager.SecurityProtocol = System.Net.SecurityProtocolType.Tls12; //the auth type

      request.PreAuthenticate = true;
      request.Headers.Add("Authorization", "Bearer " + bearerToken);
    }
    else
    {
      request.Credentials = System.Net.CredentialCache.DefaultCredentials;
    }

    using (var stream = request.GetRequestStream())
    {
      stream.Write(data, 0, data.Length);
    }

    var res = (HttpWebResponse) request.GetResponse();

    var responseString = new StreamReader(res.GetResponseStream()).ReadToEnd();

    response = responseString;
    }

![coding](https://github.com/Berkeley-MDes/24s-desinv-290/assets/157838810/843029c5-89fe-45a9-9674-08f932638561)


#### Add another code to connect 

    using System.Net;   // for requests
    using System.Text;  // for class Encoding
    using System.IO;    // for StreamReader


### 3. Drag a "Serialize Json" component to transfer your prompt to Json (ready for Grasshopper)

#### There will be totally four inputs: "prompt", "n", "size", "response_format"

![input](https://github.com/Berkeley-MDes/24s-desinv-290/assets/157838810/40c90de9-5309-4997-9bfb-dd9bcc057d22)


### 4. Connect the Input of Json to OPENAI_API_KEY C# script component. 




# Problem Set
In this problem set, students can use DALL-E AI in Grasshopper to enhance their creativity and get a sense of the combination of image and architecture. This workshop also provides a tutorial for students to introduce the DALL-E AI API to the another application, which is Grasshopper. Learning how to build the connection and the bridge between different applications or resources is a significant skills.  

## Learning Objectives & Outcomes
* students can use DALL-E AI in Grasshopper to enhance their creativity and get a sense of the combination of image and architecture. This workshop also provides a tutorial for students to introduce the DALL-E AI API to the another application, which is Grasshopper. Learning how to build the connection and the bridge between different applications or resources is a significant skills.  

## Deliverables
* A screenshot of your Grasshopper component 
* Generate the at least two images by inputing the prompt.

## Guidelines
* Set up the component of C# script which could call API key.
* Build up the bridge between the Dall-E and Grasshopper allowing users to send the request.
* Use Serialize Json to translate to the language that Grasshopper could interpret.
* Creating a gif to demonstrate your actions in Grasshopper.
 
## Rubric

* 0 pts - No attempt.
* 6 pts - Deliverables are incomplete or submitted after the deadline.
* 9 pts - A complete set of deliverables submitted on time.
* 10 pts - All steps completed on time, with a great floor plan.



