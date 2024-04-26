by Mike Ren & Ada Fang
# Use Dall-E API in Grasshopper


![0419242](https://github.com/Berkeley-MDes/24s-desinv-290/assets/157838810/16cd22e2-066b-480c-ab49-677d59766adc)




## Rationale & Intended Outcomes
In this workshop, we will delve into the inner workings of DALL-E and explore how to integrate and utilize the DALL-E API within Grasshopper. We will use the C# to bring DALLE-E API to the Grasshopper to directly generate image. By the end of this session, student could learn how to build the bridge between different applications or resources. And this skillset could help students enhance their creativity  and get a sense of the combination of image and architecture. It has the potential that the images could be used to generated to build the facade, landscape texture and even urban fabric. 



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

![image](https://github.com/Berkeley-MDes/24s-desinv-290/assets/157838810/cec85d04-ef24-4cba-99d1-36275fb2f000)



## Walkthrough

The whole process would happens in the interface of Grasshopper.

### 1. Start with a C# Script Component that could call your API key

* #### Add three inputs and name them  "url", "bearerToken", "body" 

* #### Right click every input and go to "Type Hint" > select "string"

* #### Make it two outputs which are "out" and "response".
![image](https://github.com/Berkeley-MDes/24s-desinv-290/assets/157838810/a049834c-d442-4d60-a7dd-e296813aece0)

### 2. Embedded codes to allow the C# Script Component to send the request

* #### Double click on the C# component you just created. Add specific codes to the C# script which allows you to send the request to OPEN AI.

Delete the original code and copy and paste the codes below:


using System;
using System.Collections;
using System.Collections.Generic;

using Rhino;
using Rhino.Geometry;

using Grasshopper;
using Grasshopper.Kernel;
using Grasshopper.Kernel.Data;
using Grasshopper.Kernel.Types;

using System.Net;   // for requests
using System.Text;  // for class Encoding
using System.IO;    // for StreamReader

/// <summary>
/// This class will be instantiated on demand by the Script component.
/// </summary>
public class Script_Instance : GH_ScriptInstance
{
  /// <summary>Print a String to the [Out] Parameter of the Script component.</summary>
  /// <param name="text">String to print.</param>
  private void Print(string text) { /* Implementation hidden. */ }
  /// <summary>Print a formatted String to the [Out] Parameter of the Script component.</summary>
  /// <param name="format">String format.</param>
  /// <param name="args">Formatting parameters.</param>
  private void Print(string format, params object[] args) { /* Implementation hidden. */ }
  /// <summary>Print useful information about an object instance to the [Out] Parameter of the Script component. </summary>
  /// <param name="obj">Object instance to parse.</param>
  private void Reflect(object obj) { /* Implementation hidden. */ }
  /// <summary>Print the signatures of all the overloads of a specific method to the [Out] Parameter of the Script component. </summary>
  /// <param name="obj">Object instance to parse.</param>
  private void Reflect(object obj, string method_name) { /* Implementation hidden. */ }

  /// <summary>Gets the current Rhino document.</summary>
  private readonly RhinoDoc RhinoDocument;
  /// <summary>Gets the Grasshopper document that owns this script.</summary>
  private readonly GH_Document GrasshopperDocument;
  /// <summary>Gets the Grasshopper script component that owns this script.</summary>
  private readonly IGH_Component Component;
  /// <summary>
  /// Gets the current iteration count. The first call to RunScript() is associated with Iteration==0.
  /// Any subsequent call within the same solution will increment the Iteration count.
  /// </summary>
  private readonly int Iteration;

  /// <summary>
  /// This procedure contains the user code. Input parameters are provided as regular arguments,
  /// Output parameters as ref arguments. You don't have to assign output parameters,
  /// they will have a default value.
  /// </summary>
  private void RunScript(
	string url,
	string bearerToken,
	string body,
	ref object response)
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

  // <Custom additional code> 

  // </Custom additional code> 
}


### 3. Drag a "Serialize Json" component to transfer your prompt to Json (ready for Grasshopper)

#### There will be four inputs: "prompt", "n", "size", "response_format"

![input](https://github.com/Berkeley-MDes/24s-desinv-290/assets/157838810/40c90de9-5309-4997-9bfb-dd9bcc057d22)

* Drag a panel to type your prompt
* "n" means that how many images you would like to generate. You can make it through "number slider" component.
* To adjust the "size" of the image, we will use "Expression" component to keep the image in a specific format. 

  We will have only one variable "x" > double click on the middle to change the expression: Format("{0}x{0}", x) 
* For the response format, please type "b64_json" in a panel and connect. 



### 4. Connect the Input of Json to OPENAI_API_KEY C# script component. 




# Problem Set
* This tool helps students explore parametric facade design concepts by leveraging AI-generated imagery and image sampling techniques. 
* Students could create custom terrain and bump maps to simulate diverse landscapes. 
* This tool facilitates the generation of urban fabric and urban mapping, enabling students to visualize and analyze complex urban environments


## Learning Objectives & Outcomes
* Get to know and take advantage of C# script, jsWan and Flyfire.
* Learn to bring the Dall-E API to diverse design tools such as Grasshopper.


## Deliverables
* A screenshot of your Grasshopper component 
* Generate the at least two images by inputing the prompt.

## Guidelines
* Set up the component of C# script which could call API key.
* Build up the bridge between the Dall-E and Grasshopper allowing users to send the request.
* Use Serialize Json to translate to the language that Grasshopper could interpret.
* Create a gif to demonstrate your actions in Grasshopper.
 
## Rubric

* 0 pts - No attempt.
* 6 pts - Deliverables are incomplete or submitted after the deadline.
* 9 pts - A complete set of deliverables submitted on time.
* 10 pts - All steps completed on time, with a great floor plan.



