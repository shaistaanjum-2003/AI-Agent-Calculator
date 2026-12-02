\# Basic AI Agent with Gemini and a Calculator Tool



\## Project Overview

This is my first basic AI agent project built using Python and the Gemini API. The agent answers arithmetic questions by using a custom Python calculator tool.



\## Features

\- Uses Gemini as the Large Language Model (LLM).

\- Provides a Python calculator function as a tool.

\- Uses system instructions to guide the agent.

\- Demonstrates how an LLM can call a tool and use its result.



\## How It Works

1\. The user asks a math question.

2\. Gemini understands the question and decides to use the calculator tool.

3\. Python executes the calculation.

4\. The result is returned to Gemini.

5\. Gemini provides the final answer.



\*\*Workflow:\*\*  

`User Question → Gemini LLM → Calculator Tool → Tool Result → Final Answer`



\## Technologies Used

\- Python

\- Google Gemini API

\- Google Gen AI SDK

\- Google Colab



\## Setup and Run

1\. Open the project notebook in Google Colab.

2\. Install the Google Gen AI SDK:



&#x20;  ```python

&#x20;  %pip install -q google-genai

&#x20;  ```



3\. Add your Gemini API key to Colab Secrets with the name `GEMINI\_API\_KEY`.

4\. Run the Python code below.



\## Code



```python

from google import genai

from google.colab import userdata

from google.genai import types



\# Connect to Gemini

api\_key = userdata.get("GEMINI\_API\_KEY")

client = genai.Client(api\_key=api\_key)



\# Define the calculator tool

def calculator(expression: str):

&#x20;   """Calculate a basic arithmetic expression."""

&#x20;   return eval(expression, {"\_\_builtins\_\_": {}}, {})



\# Ask Gemini to use the calculator

response = client.models.generate\_content(

&#x20;   model="gemini-2.5-flash",

&#x20;   contents="What is 125 multiplied by 8? Use the calculator tool.",

&#x20;   config=types.GenerateContentConfig(

&#x20;       system\_instruction=(

&#x20;           "You are a helpful math agent. "

&#x20;           "For arithmetic calculations, use the calculator tool. "

&#x20;           "Answer clearly using the tool result."

&#x20;       ),

&#x20;       tools=\[calculator]

&#x20;   )

)



print(response.text)

```



\## Example



\*\*Input:\*\* What is 125 multiplied by 8?  

\*\*Output:\*\* 1000



\## Learning Outcome

Through this project, I learned how to connect an LLM with a Python function and how an AI agent can use a tool to complete a task.



\## Note

This is a learning project. The calculator uses `eval()` for a simple demonstration. It should not be used with untrusted input in a real-world application; a safer calculation method is needed for production use.



