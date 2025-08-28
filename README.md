# Explore Google ADK

Specially w.r.t. Agent to Agent (A2A) protocol, and related interoperability benefits.

## Create environment

```bash
mkdir google-adk-cauldron
cd google-adk-cauldron
uv init
```

Modify `pyproject.toml` to:

```toml
[project]
name = "google-adk-cauldron"
version = "0.1.0"
description = "Explore Google ADK specially w.r.t. A2A and related interoperability benefits"
readme = "README.md"
requires-python = ">=3.12"
dependencies = [
    "google-adk"
]
```

## Create Agent Project

Let's create the following project structure:

```
parent_folder/
    multi_tool_agent/
        __init__.py
        agent.py
        .env
```

---
**multi_tool_agent/__init__.py**  

```python
from . import agent
```

---
**multi_tool_agent/agent.py**  
A very simple agent implementation 

```python
import datetime
from zoneinfo import ZoneInfo
from google.adk.agents import Agent

def get_weather(city: str) -> dict:
    """Retrieves the current weather report for a specified city.

    Args:
        city (str): The name of the city for which to retrieve the weather report.

    Returns:
        dict: status and result or error msg.
    """
    if city.lower() == "new york":
        return {
            "status": "success",
            "report": (
                "The weather in New York is sunny with a temperature of 25 degrees"
                " Celsius (77 degrees Fahrenheit)."
            ),
        }
    else:
        return {
            "status": "error",
            "error_message": f"Weather information for '{city}' is not available.",
        }


def get_current_time(city: str) -> dict:
    """Returns the current time in a specified city.

    Args:
        city (str): The name of the city for which to retrieve the current time.

    Returns:
        dict: status and result or error msg.
    """

    if city.lower() == "new york":
        tz_identifier = "America/New_York"
    else:
        return {
            "status": "error",
            "error_message": (
                f"Sorry, I don't have timezone information for {city}."
            ),
        }

    tz = ZoneInfo(tz_identifier)
    now = datetime.datetime.now(tz)
    report = (
        f'The current time in {city} is {now.strftime("%Y-%m-%d %H:%M:%S %Z%z")}'
    )
    return {"status": "success", "report": report}


root_agent = Agent(
    name="weather_time_agent",
    model="gemini-2.0-flash",
    description=(
        "Agent to answer questions about the time and weather in a city."
    ),
    instruction=(
        "You are a helpful agent who can answer user questions about the time and weather in a city."
    ),
    tools=[get_weather, get_current_time],
)
```

---

To use language models ADK supports multiple model gateways:

1. Google AI Studio (Google Models only)
2. Google Cloud Vertex AI (Google + Partner Models)

Let's start by getting a google api key using Google AI Studio here: https://aistudio.google.com/apikey

Now let's update our `.env` for the agent with the key

**multi_tool_agent/.env**  

```python
GOOGLE_GENAI_USE_VERTEXAI=FALSE
GOOGLE_API_KEY=PASTE_YOUR_ACTUAL_API_KEY_HERE
```

## Run Agent

Navigate to the parent directory of the agent:

```
parent_folder/      <-- navigate to this directory
    multi_tool_agent/
        __init__.py
        agent.py
        .env
```



### Run using Dev UI

Best if you want the full debugging, and tracing experience

```bash
adk web
```

Open the URL provided (usually http://localhost:8000 or http://127.0.0.1:8000) directly in your browser.


https://github.com/user-attachments/assets/1a5d0d6f-4129-483f-a8b4-8f1553f8cedc


### Run using Command Line

```bash
adk run multi_tool_agent
```

### Explore via the API

```bash
adk api_server
```


https://github.com/user-attachments/assets/5ae3b007-6a11-4016-bca4-a00b158d71c2


