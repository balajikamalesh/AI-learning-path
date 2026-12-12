# Running Gemini and local LLMs using OPENAI
- OpenAI provides a way to connect to other LLMs usisng the "base_url" param

## Implementation using GEMINI

```py
import os

from dotenv import load_dotenv
from openai import OpenAI

GEMINI_BASE_URL = "https://generativelanguage.googleapis.com/v1beta/openai/"

load_dotenv(override=True)

google_api_key = os.getenv("GOOGLE_API_KEY")

gemini = OpenAI(
    base_url=GEMINI_BASE_URL,
    api_key=google_api_key
)

response = gemini.chat.completions.create(
    model="gemini-3.1-flash-lite",
    messages=[
        {"role": "user", "content": "Tell me a fun fact"}
    ]
)

print(response.choices[0].message.content)
```

## Implementation using local LLM

```py
from openai import OpenAI
OLLAMA_BASE_URL = "http://localhost:11434/v1"

ollama = OpenAI(base_url=OLLAMA_BASE_URL, api_key='ollama')

response = ollama.chat.completions.create(model="llama3.2", messages=[{"role": "user", "content": "Tell me a fun fact"}])

response.choices[0].message.content
```

# Build a website summarizer using local LLM