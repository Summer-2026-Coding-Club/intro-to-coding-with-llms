# Intro to Agentic Development

Hello! I made this repo to act as an introductory guide to agentic development. This means coding with the help of Agents or LLMs (ChatGPT,Claude,Gemini).

Since ChatGPT was released, software development has changed very quickly and is still changing. LLMs can be a huge help for coding, but they are also unpredictable. If they are wrong, they can slow us down or even cause damage.


## LLMs and Agents

This will not go too deep into the "What is an LLM?" side of things. It will stay more focused on how to use these tools well.

At a high level, think of an LLM as a smart text box. You give it a question, and it gives you an answer. An agent is powered by an LLM, but it can also do things. It can look at files, run commands, edit code, and use tools on your computer.

Here is a simple way to picture the difference.

Imagine you made a small game and the jump button suddenly stopped working. You ask:

> Can you check my game folder and tell me why the player will not jump?

A regular LLM is like texting a smart person without sending them the files. It can give good guesses, like "maybe the jump function is not being called" or "maybe the key press is not connected." But it cannot actually open your project unless you paste the code into the chat.

An agent is still powered by an LLM, but it also has tools. If you give it access, it can look through the project, open files, search for the jump code, run commands, and use what it finds before answering.

A simple version of what the agent might do is:

1. Read your question.
2. Notice that it needs to inspect the project.
3. Look through the folder for likely files.
4. Open the file that handles the player controls.
5. Find the jump code.
6. Explain the problem, or make a change if you asked it to.

The important idea is this: the LLM does the thinking and explaining, while the agent adds the ability to take actions on your computer. That is why agents are useful for coding. They can answer based on the real project instead of only guessing from the words in your prompt. This is also why they can be dangerous and should be used with caution (Funny news story: [Agent-Deletes-Company-Database](https://www.livescience.com/technology/artificial-intelligence/i-violated-every-principle-i-was-given-ai-agent-deletes-companys-entire-database-in-9-seconds-then-confesses))


## What model should I use?

For most people, the exact model matters less than how you use it. A clear prompt, good context, and checking the answer will usually matter more than switching between two top models.

A simple rule:

- Use a free or cheaper model for small tasks, like explaining code, writing a README section, or brainstorming.
- Use a stronger model for harder tasks, like debugging a real app, changing several files, or working on something you do not want to break.
- For important code, ask the agent what it checked and run the tests before trusting the answer.

The main hosted options change often, so always check the official pricing pages:

- **OpenAI / ChatGPT**: [ChatGPT pricing](https://chatgpt.com/pricing/) has a free plan and paid options. Most beginners should start with Free. If you need more, look at the lowest paid option available to you, usually Go or Plus.
- **Anthropic / Claude**: [Claude pricing](https://claude.com/pricing) has a free plan and Claude Pro, which is the main paid individual plan to know about.
- **Google / Gemini**: [Gemini subscriptions](https://gemini.google/subscriptions/) has a free plan and lower-cost paid plans like Google AI Plus or Google AI Pro. Google also has a [Gemini for Students](https://gemini.google/students/) page, but student offers can change by country and date.

There are also **open-source / open-weight models**. These are models you can download and run yourself, sometimes fully offline. The upside is more control, privacy, and no normal chat subscription. A big downside is that are usually not as strong as the best paid models for difficult coding or reasoning tasks.

## Prompting

A prompt is more than just a question. A good prompt gives the model enough direction to understand the job, the rules, and what a good answer should look like.

- **Context**: Background information the model needs. This could be the project goal, what file you are working on, what broke, or what you already tried.
- **System Instructions**: Rules for how the model should behave. For example: be brief, do not change unrelated files, explain risky changes before making them.
- **Chain of thought / reasoning guidance**: You usually do not need the model to print every thought. What you want is a short plan, the important checks it made, and why it chose the final answer.
- **Providing examples**: Examples show the model the style or format you want. This helps when you want a specific type of answer, like a bug report, code review, or README section.

Example prompt with each part marked:

```text
[System Instructions]
You are a careful assistant helping someone write Python code.
Keep your answer short and practical.
Do not invent details that were not provided.

[Context]
I am building a weather app. The app is supposed to show today's temperature, but it shows yesterday's temperature instead.
weatherApp.py:

# My weather app code
def main():
    today_temp = get_temperature(today())
    yesteday_temp = get_tempature (today(-1))
    show_temperature(yesteday_temp)
    ...

[Example Output]
Change: Describe the code change
Confidence: Describe your confidence on a scale 0-100%
```
And an answer for this prompt may look like:
```
Change: weatherApp.py line 5 should be show_temperature(today_temp)
Confidence: 99%
```

You do not need to format your prompts like this. Something similar to this is what happens behind the scenes when you use ChatGPT or Claude, they add this extra stuff like system instructions because it performs better. There is not one single best way to format prompts, but when the agent/LLM cannot solve my task or answer correctly, adding examples or asking for its reasoning can be very helpful.
## IDE / Agent Apps

An IDE is the app where programmers write code. VS Code is one popular IDE. Many coding agents can plug into an IDE, which means the agent can see your project files while you work.

There are three common ways to use a coding agent:

- **In your IDE**: This feels like chatting with the agent next to your code. Good for beginners because you can see the files and changes clearly.
- **In a desktop app**: This gives the agent its own app window where it can work on a project.
- **In the terminal / CLI**: This is more keyboard-focused. A CLI is a command line tool, which means you talk to the agent by typing commands in a terminal.

Popular beginner-friendly places to start:

- **OpenAI Codex**: [Codex](https://developers.openai.com/codex) can work in an app, IDE extension, terminal, or browser. The [Codex quickstart](https://developers.openai.com/codex/quickstart) is the best starting link.
- **Claude Code**: [Claude Code](https://claude.com/product/claude-code) works in the terminal, IDE, desktop app, and browser. It is popular for coding because it can understand a codebase, edit files, and run tests.
- **Gemini Code Assist / Gemini CLI**: [Gemini Code Assist agent mode](https://docs.cloud.google.com/gemini/docs/codeassist/use-agentic-chat-pair-programmer) works inside IDEs like VS Code, and [Gemini CLI](https://developers.google.com/gemini-code-assist/docs/gemini-cli) lets you use Gemini from the terminal.

When using an agent UI, you may see a few settings:

- **Chat vs Agent**: Chat usually answers questions. Agent can inspect files, edit code, and run commands.
- **Model**: The brain the agent uses. Stronger models are usually better for harder tasks.
- **Reasoning / thinking level**: How much time the model should spend thinking. Use more for hard bugs and less for quick questions.
- **Permissions**: What the agent is allowed to do without asking. Beginners should keep this strict and approve changes one at a time.

Start with small tasks. For example: "Explain this file", "Find the bug but do not edit yet", or "Make this button blue and show me the diff." Once you trust the workflow, you can ask for bigger changes.

## Building Agents

Another great thing you can do with agents is build your own. This is different from using Codex, Claude Code, or Gemini Code Assist. In those tools, someone else already built the agent workflow for you. When you build an agent yourself, you are wiring the pieces together.
- Choosing the LLM.
- Writing the instructions.
- Connecting tools the agent can use.
- ...

The [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents) is one way to build agents with Python or TypeScript. It helps you create agents, give them tools, add handoffs, add guardrails, and inspect traces. Other popular options include [LangGraph](https://www.langchain.com/langgraph), [LlamaIndex agents](https://developers.llamaindex.ai/python/framework/use_cases/agents/), [CrewAI](https://docs.crewai.com/), and [Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/).

This guide is not focused on building agents from scratch. It is mostly about using agents that already exist for coding, learning how to prompt them, and understanding enough to stay in control.

## End

There are no stupid questions to ask an LLM or agent. That is what they are for. Sometimes I ask for huge file changes. Sometimes I ask it to change one word. Both are fine.

The only real problem is when you and the agent are not on the same page. For example, if you say:

> Make the website better.

The agent might redesign the whole page, change colors, move buttons, and rewrite text. Maybe that is what you wanted, but maybe you only meant:

> Make the button text easier to read, but do not change the layout.

Small, clear instructions usually work better than big vague ones. Ask questions, check what the agent is doing, and do not be afraid to stop it and correct it.
