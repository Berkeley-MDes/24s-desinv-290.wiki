by ZHANG Lingxiu
# Creating and Accessing Knowledge Graphs with AI

<img src="https://raw.githubusercontent.com/Berkeley-MDes/24s-desinv-290/main/lambda-pictures/title.png" width="75%">

## Rationale & Intended Outcomes
I believe the impact of designers goes far beyond CAD, wireframing, or prototyping. What ties all of these activities together is the ability to use visual mediums to communicate and negotiate meaning, to clarify ideas, and to align teams. I believe this is a core role of design in any organization.

Therefore, I am fascinated by the possibility to leverage AI/ML technologies to facilitate the visual communication, meaning negotiation and alignment process. As we’ve read and discussed in our Design Frameworks course, concept maps, alignment diagrams, and various frameworks are powerful tools for exactly this.

In this workshop, you'll learn how to hook up a bunch of technologies in order to create graph databases natural text and query them.


## Resources
https://platform.openai.com/api-keys

https://www.diffbot.com/

https://neo4j.com/cloud/platform/aura-graph-database/


## Preparatory Steps
Create an account on all of the sites above and save the API keys for each!

## Walkthrough
Open the Colab notebook: https://colab.research.google.com/drive/1re524rQnYl3lkIcxNUhcHMjWk3QVCHt6?usp=sharing

### Step 1: Install LangChain and OpenAI integration
Run code block.

### Step 2: Set up an environment variable with your OpenAI API key:

1. Go to https://platform.openai.com/api-keys
2. Create a new API key called "LangChain Workshop"

<img src="https://raw.githubusercontent.com/Berkeley-MDes/24s-desinv-290/main/lambda-pictures/openai1.png" width="75%">

3. Click the key on the left sidebar to edit the "Secrets" for this notebook.

<img src="https://raw.githubusercontent.com/Berkeley-MDes/24s-desinv-290/main/lambda-pictures/openai2.png" width="75%">

4. Add a new secret and paste the API key into "value"
5. Name the key "OPENAI_API_KEY"
6. Turn on Notebook access

<img src="https://raw.githubusercontent.com/Berkeley-MDes/24s-desinv-290/main/lambda-pictures/openai3.png" width="75%">

Run the code block.

### Step 3: Set up Diffbot. 
This is the tool that extracts entities, relationships, and semantic context from unstructured text.

You'll need to get an API key and add it to Colab in the same way as the OpenAI API key.
1. Go here and sign up: https://www.diffbot.com

<img src="https://raw.githubusercontent.com/Berkeley-MDes/24s-desinv-290/main/lambda-pictures/diff1.png" width="75%">

2. Find your API token on the upper right corner.

<img src="https://raw.githubusercontent.com/Berkeley-MDes/24s-desinv-290/main/lambda-pictures/diff2.png" width="75%">

3. Same as step 2, except name is "DIFFBOT_API_KEY"

<img src="https://raw.githubusercontent.com/Berkeley-MDes/24s-desinv-290/main/lambda-pictures/diff3.png" width="75%">

### Step 4: Set up a Neo4j instance using their free cloud service. 
This is the graph database we'll be using.

You'll need to get an API key if you haven't already..
https://neo4j.com/cloud/platform/aura-graph-database/

Create an account,

<img src="https://raw.githubusercontent.com/Berkeley-MDes/24s-desinv-290/main/lambda-pictures/neo0.png" width="75%">

and make sure you download or save the API key "NEO4J_API_KEY" Add the API key to colab. 
 
 <img src="https://raw.githubusercontent.com/Berkeley-MDes/24s-desinv-290/main/lambda-pictures/neo3.png" width="75%">
 
 Then paste the URI of your new instance into the "url" field in the code block below this text in Colab.
 
 Spin up a new instance by clicking the instance button

 <img src="https://raw.githubusercontent.com/Berkeley-MDes/24s-desinv-290/main/lambda-pictures/neo1.png" width="75%">

Open the graph explorer by clicking "open":

<img src="https://raw.githubusercontent.com/Berkeley-MDes/24s-desinv-290/main/lambda-pictures/neo2.png" width="75%">

Run the code block.

### Step 5: Now you're ready to take some text and transform it into a graph database! Start with the example text, or use a short paragraph describing some people and their relationships - diffbot works best with people.

If you're using long pages of text, note that diffbot's API has a maximum of 100,000 characters per document / text. That's about 15,000 words.

You can also uncomment the wikipedia code to directly fetch a wikipedia page!

Run the code block. The output should like this, with nodes = [x] array not empty. If is is, something went wrong with either your test or Diffbot.

<img src="https://raw.githubusercontent.com/Berkeley-MDes/24s-desinv-290/main/lambda-pictures/diff4.png" width="75%">

### Step 5.1: Load the graph documents into the knowledge graph.
Run the code block.

### Step 6: Run a LangChain chain to query the database!
Run the code block, edit the prompt, but make sure to be precise with your words, the model isn's good at alternative spellings.

You should see the cypher create a logic for the response, and the context should include the relevant entities/relationships you're looking for.

<img src="https://raw.githubusercontent.com/Berkeley-MDes/24s-desinv-290/main/lambda-pictures/chain1.png" width="75%">


# Problem Set
The goal here is to get text-to-graphs working, test its limits and think about its use cases in design.

## Learning Objectives & Outcomes
Learn how to put together text-to-graph using APIs, and explore their current limits.

## Deliverables
(Due by Friday 3/1 2024 11:59PM)
1. A screenshot of a successful graph database query using text you provided, and a screenshot of the Neo4j workspace showing some visual relationship between nodes in the database.
2. Test at least **two** different genres of text in the database and comment on how well Diffbot handles each one. You want to test the limits here!
3. In up to a paragraph, speculate if a future version of this technology might be useful in design contexts, and discuss the limitations of the current technology as implemented in Diffbot.

## Guidelines
Get the code working and then test out two of your own texts in different genres, if you have bugs feel free to slack me! 

## Rubric
1. 10/10 - Both screenshots present. 5/10 - One missing. 0/10 - Not present.
2. 10/10 - Selection of texts and queries exposes interesting limitations of the Diffbot NLP system. 8/10 - Selection of two genres of texts present but does not reveal any limitations of the NLP system. 5/10 - One text missing. 0/10 - Not present.
3. 10/10 - Insightful speculations, clear discussion of limitations. 7/10 - Reiterating exactly what was said in class. 0/10 - Not present.



