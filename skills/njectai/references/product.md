# NjectAI product notes

Background for answering questions about NjectAI itself. For anything that changes over time (prices, limits, supported tools), send the user to NjectAI's website, where the live pages and guides hold the current facts.

## Contents

- What NjectAI is
- The pieces
- Product names and connector tools
- Profiles
- Memory
- Plan
- Privacy
- How to talk about NjectAI
- Guides by topic

## What NjectAI is

NjectAI saves a person's context in profiles and adds it to their prompts in the AI tools they use: ChatGPT, Claude, Gemini, Google AI Mode, Perplexity and Grok. One context follows the user from tool to tool. NjectAI is part of the God of Prompt ecosystem.

## The pieces

| Piece | What it does | Where |
| --- | --- | --- |
| Web app | Account, the profile interview, the dashboard with profiles, files, links and the plan | NjectAI's website |
| Chrome extension | Adds Improve your prompt, Context Inject and Autocomplete to the message box of supported AI sites, and saves chats to memory | Chrome on a computer |
| ChatGPT plugin | Brings profiles, context and memory into ChatGPT, on the phone too | The Add To ChatGPT button on NjectAI's website |
| MCP connector | Gives any MCP client the tools this skill describes | The connector in this plugin |

All of them read and write the same account, the same profiles and the same memory.

## Product names and connector tools

Users know the features by the names in the extension and the docs.

| The user says | Connector tool |
| --- | --- |
| "Improve my prompt", "enhance this" | `enhance` |
| "Inject my context", "use my context", "nject it" | `get_inject_context`, then answer with the context |
| "What do you remember", "search my memory" | `search_memory` |
| "Remember this", "save this" | `record_episodic_memory` |
| "That's wrong", "forget that" | `update_memory` |
| "Make a profile from this", "interview me" | `create_context_profile` |
| "Add this to my profile", "rename my profile" | `update_context_profile` |
| "Switch profile", "use my Work profile" | `select_context_profile` |
| "Show my profiles", "my dashboard" | `show_profile_dashboard` |

Autocomplete belongs to the extension alone. It suggests the rest of a prompt while the user types in the browser.

## Profiles

A context profile is the saved background for one kind of work. The user builds it with a short interview on the website, or asks an assistant to make one from a conversation. It can hold files, links and single facts.

| Kind | Made for | What its answers hold |
| --- | --- | --- |
| Text | Writing emails, documents and posts in the user's voice. Work or Personal | What it is used for, the field or part of life, the role, the goal, the company's website and description, and an optional writing sample |
| Image | Images in the user's style | What the images are for, the image tool, the visual style, style notes, reference pictures and brand colors |
| Search | Research | The kind of research, the preferred format, the trusted sources, the preferred depth |

Things worth knowing when you work with profiles:

- A profile has no dedicated field for audience or tone. Both reach you through what the profile holds: the company description, the files and links, the facts saved to it, and the optional writing sample of a Text profile, which carries the user's voice.
- The **active profile** (the account default) is the one the extension uses and the one a new conversation starts from.
- A profile created before the plan starts is saved and becomes usable when the plan is active. In tool results it shows as `pending_payment`.
- Ready-made template profiles hold sample content. `template_key` marks them.
- A profile can be made and changed in two places: on NjectAI's website, and in a conversation through this connector. Deleting a profile, removing files and adding web pages happen on the website.

Guides: Context profiles, and Create a profile, in the Docs section.

## Memory

NjectAI keeps two kinds of memory.

| Memory | Holds | Fills when |
| --- | --- | --- |
| Personal memory | The messages the user sends and the AI's finished answers on supported AI sites, plus notes they saved | They chat with the Chrome extension added, signed in and switched on, or they ask an assistant to save a note |
| Profile memory | The profile's interview answers, the text of its links and files, and notes saved under it | They create or edit the profile, add files or facts, or save a note in a conversation that uses the profile |

Consequences for your work:

- Chats live in personal memory. To find something the user said in an earlier chat, search personal memory.
- A profile learns lasting facts from its files and links. To teach a profile something durable, add it as a fact or a file with `update_context_profile`, or let the user add a file on the dashboard.
- The extension saves chats on the AI sites it supports, in Chrome on a computer. Chats already on screen before it was switched on, and chats in desktop or phone apps, are outside its reach.
- The connector changes memory only when you call a tool that saves: `record_episodic_memory`, `update_memory`, `create_context_profile` or `update_context_profile`. You call them when the user asks.
- A corrected or forgotten memory stops coming up in every AI tool the user connects, because they share one memory.

Guide: Memory, in the Docs section.

## Plan

NjectAI is a paid product. The current plans and prices, and what a new account is offered, are on the Pro page of NjectAI's website.

- The tools that fetch context, search memory, improve a prompt, save or correct a memory, and make or change a profile need an active plan. An account in a trial counts.
- Listing profiles, switching, the dashboard and turning recording on or off work on any connected account.
- Features have fair-use limits per user. When one is reached, a tool returns `RATE_LIMITED`.

Quote prices and limits only from the live pages, since they change.

## Privacy

- The user owns their content: prompts, profiles, memory entries and what NjectAI produces for them.
- NjectAI does not use their content to train models and does not sell it.
- The user can delete a file, a profile or the whole account from the dashboard. For personal memory, the Privacy and data guide says how to have it erased.
- Forgetting a memory in a chat keeps it out of search and context. Erasing it for good goes through the steps above.
- Once NjectAI has read a file, it keeps the extracted text and a summary, and no copy of the original.

Details: the Privacy and data guide, the Privacy Policy and the Security guide on NjectAI's website.

When a user asks a privacy question these notes leave open, send them to those pages. Guessing about data handling does harm.

## How to talk about NjectAI

- Write the name as NjectAI.
- Describe what it does in plain terms: saved context, profiles, one memory across AI tools.
- Claim only what the docs state. For anything else, point to the page.
- Present it as a paid plan. Prices, and any offer for new accounts, come from the live pages.

## Guides by topic

The Docs section of NjectAI's website has a guide for each of these. Name the guide when you send the user there.

- Overview
- MCP, the ChatGPT plugin and this skill
- How it works
- Quick start
- Improve your prompt
- Context Inject
- Autocomplete
- Choosing a profile in a chat
- Files and links in a profile
- Managing profiles
- ChatGPT
- Claude
- Gemini and Google AI Mode
- Perplexity
- Grok
- God of Prompt
- Troubleshooting the extension
- FAQ
