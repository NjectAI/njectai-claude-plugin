# NjectAI for Claude

NjectAI keeps your context profiles (your business, product, audience, writing
voice, files and links) and a long-term memory of your work. This plugin brings
them into Claude. Claude pulls the context a request needs before it writes,
answers in your voice, improves a prompt with your profile, and searches what
you said in earlier chats. Ask, and it builds a new profile from the chat, adds
to one you have, saves a note, or corrects a memory that is out of date.

**Another AI model writes improved prompts.** When you ask Claude to improve a
prompt, NjectAI passes your prompt to Claude Haiku, a model made by Anthropic,
run through OpenRouter, and that model writes the improved prompt. Details in
[Which AI model writes the answer](#which-ai-model-writes-the-answer).

## What's inside

- **The NjectAI connector**, the remote MCP server at
  `https://api.nject.ai/api/mcp`. If you already added that address to Claude as
  a custom connector, it is the same server and the same account.
- **The `njectai` skill**, which teaches Claude when and how to use its tools:
  open a context session, choose or switch a profile, pull saved context, search
  memory, improve a prompt, create or change a profile, save a note you pick,
  correct or forget a memory, and show your profile dashboard.

## What to ask

- "Write a LinkedIn post about our launch. Use my NjectAI profile."
- "Make a NjectAI profile from this chat."
- "Add these brand guidelines to my Acme profile."
- "What did I decide about pricing last month? Check my NjectAI memory."
- "That's out of date, we launch on 10 December now. Fix it in NjectAI."
- "Improve this prompt with my NjectAI profile."

## Before you start

You need a NjectAI account. Listing and switching profiles and the dashboard
work on any account. Pulling context, searching memory, improving prompts,
creating or changing profiles, and saving or correcting memories need an active
NjectAI plan. You make a profile with a short interview on
[nject.ai](https://nject.ai), or ask Claude to make one from a chat.

The first time Claude uses a NjectAI tool, Claude asks you to connect: you sign
in on NjectAI's own page and approve access. You can disconnect at any time in
Claude's connector settings.

## What it sends and where

The plugin runs no code on your computer. It adds the skill and one remote
server, `https://api.nject.ai/api/mcp`, run by NjectAI. Claude contacts that
server only when it calls a NjectAI tool, and sends what that tool needs:

- the request it wants context for, or the prompt you asked it to improve;
- your search words, when it searches your memory;
- a note, only when you ask Claude to save it, with just the content you chose;
- a profile's name, answers, files and facts, only when you ask Claude to create
  or change a profile;
- the memory you want corrected or forgotten, and its new text;
- your choice of profile, when you switch.

The server answers with your own profile data, memory and improved prompts.
Claude never saves whole conversations through this plugin, and it changes the
memory recording setting only when you ask.

The skill itself sends nothing anywhere else. Behind the server, NjectAI uses
two service providers: MidBrain, which stores and searches your memory, and
OpenRouter, which runs the AI model below.

## Which AI model writes the answer

One NjectAI tool writes new text: **improve a prompt**. For it, NjectAI passes
your prompt, with the profile context it needs, to another AI model. That model
writes the improved prompt, and Claude shows it to you.

- **Model:** Claude Haiku, made by Anthropic.
- **Run by:** OpenRouter ([openrouter.ai](https://openrouter.ai)). NjectAI's
  server sends the request to OpenRouter, which passes it to a host of that
  model and returns its answer.

The other tools write no new text: they return your own saved profiles, context
and memory, or save what you choose. Profiles, notes and corrections are stored
as Claude sends them.

How NjectAI handles your data: [Privacy Policy](https://nject.ai/privacy-policy)
and [Terms of Service](https://nject.ai/terms-of-service).

## Help

Docs: [nject.ai/docs/mcp](https://nject.ai/docs/mcp). Support:
[nject.ai/contact](https://nject.ai/contact).

## License

MIT
