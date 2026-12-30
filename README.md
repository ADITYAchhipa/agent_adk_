# Aditya’s Agent Recipes

I’ve organized 32 [Agent Development Kit](https://adk.dev) recipes around
questions I want to explore. How does an agent choose a tool? What does it
remember between conversations? How can it check its own work?

[Core patterns](core/) · [Community recipes](contrib/) · [Retail plugin](plugins/retail/) · [Contributor guide](CONTRIBUTING.md)

## Pick a starting point

| I want to… | Start here | What to look for |
| --- | --- | --- |
| Give an agent a new skill | [Blog writing assistant](contrib/python/agent-skills-tutorial/) | How a short skill description leads the agent to detailed instructions |
| Research a question | [Deep Search](core/python/deep-search/) | How the agent spots gaps, searches again, and cites its sources |
| Remember a preference | [Cross-session memory](core/python/cross-session-memory/) | What gets saved and retrieved when a new conversation starts |
| Talk to an agent | [Voice agent](core/python/adk-voice-agent/) | How the agent handles interruptions during a live conversation |
| Check an answer | [LLM auditor](contrib/python/llm-auditor/) | How a second agent evaluates claims in a response |
| Search a product catalog | [Retail product search](contrib/python/retail-product-search/) | How a shopper’s description becomes a search query |

## Run the blog writing assistant

Start with Python 3.11 or newer, [uv](https://docs.astral.sh/uv/), and a
[Gemini API key](https://aistudio.google.com/apikey). Run these commands
from the project root on your first visit.

```bash
cd contrib/python/agent-skills-tutorial
uv sync
cp .env.example app/.env
```

Set `GOOGLE_API_KEY` in `app/.env` and check that `MODEL_NAME` names a model
available to your account. Keep this file private. Then launch the web interface
from the same directory.

```bash
uv run adk web
```

Open the local URL printed in your terminal, select **app**, and try this prompt.

> Write a short introduction to a blog post about growing herbs on a balcony.
> Then review the title and introduction for search visibility.

Look for the writing and SEO skills in the tool calls. To see what the agent
read, compare the [blog writer instructions](contrib/python/agent-skills-tutorial/app/skills/blog-writer/SKILL.md)
with the [SEO checklist in Python](contrib/python/agent-skills-tutorial/app/agent.py).

## Explore the collection

- [Core](core/) covers patterns you can reuse in another agent.
- [Community recipes](contrib/) cover complete workflows. Compare the financial advisor in Python, Go,
  Java, Kotlin, and TypeScript to see how each SDK handles the same task.
- [Plugins](plugins/) bundle skills for coding assistants. The retail plugin
  includes product search and virtual try-on.

Each recipe has its own setup guide. Some use paid APIs or provision cloud
resources. Check the requirements before running a recipe and use test data.

## Contribute

See the [contribution guide](CONTRIBUTING.md) to report a bug or propose a
recipe. The [checklist](docs/recipe-checklist.md) covers validation and testing.

## Credits and license

This is my independent edition of [Google’s ADK Recipes](https://github.com/google/adk-recipes).
I reorganized the guides and adapted the setup instructions for this collection.
The original recipes and contributions remain under the [Apache License 2.0](LICENSE).
