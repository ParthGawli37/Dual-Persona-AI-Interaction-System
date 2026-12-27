# LECH: a dual-persona AI assistant

LECH is a text chat for the terminal with two AI personas you switch between. It is a personal, experimental project
for someone who is learning QA automation and wants to think and speak more clearly.

| Persona | What it is for | AI service |
|---|---|---|
| **JARVIS** (starts first) | Short, direct answers on QA, automation and AI, with next steps | Groq, `openai/gpt-oss-20b` |
| **Sadie** | Calm, natural conversation practice | OpenRouter, `openrouter/free` (it picks a free model) |

## Run it

You need Python 3.10 or newer, a [Groq key](https://console.groq.com/keys) for JARVIS and an
[OpenRouter key](https://openrouter.ai/keys) for Sadie.

```bash
git clone https://github.com/ParthGawli37/Dual-Persona-AI-Interaction-System.git
cd Dual-Persona-AI-Interaction-System
pip install requests python-dotenv
```

Make a file named `.env` in the project folder with your keys. Git ignores it, so it stays on your computer:

```text
GROQ_API_KEY=your-groq-key
OPENROUTER_API_KEY=your-openrouter-key
```

Then start it from the project folder:

```bash
python main.py
```

## Commands

| Type | What happens |
|---|---|
| `/jarvis` or `/sadie` | Switch persona |
| `search <topic>` | Show the Wikipedia summary of a topic, without using AI |
| A message with "weather", "temperature", "hot", "cold", "warm" or "rain" | Show the current weather in Mumbai |
| `/clear` | Clear the screen |
| `exit` | Quit |

## How it works

- Each persona remembers the last three exchanges separately, until you quit.
- Topics you mention often, such as API testing or automation, are counted in `core/memory.db` and shape later answers.
- Each message goes to the AI service together with the time of day, a short user profile written in
  `brain/manager.py`, and those topics. Change the profile there to describe yourself.
- JARVIS greets you once a day.

| Path | What it holds |
|---|---|
| `main.py` | The chat loop and the commands |
| `brain/` | Choosing the persona, building the prompt, calling Groq and OpenRouter |
| `core/` | Memory, time of day, Wikipedia search and weather |

## Not finished yet

- "Trending" topics are a fixed list, not live news.
- Voice (`modules/voice_engine.py`) and a local model through Ollama (`brain/ollama.py`) are written but not connected.
  The settings in `config/settings.py` have no effect yet.

## Author

Parth Gawli
