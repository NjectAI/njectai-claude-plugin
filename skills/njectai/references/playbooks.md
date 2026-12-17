# NjectAI playbooks

Worked examples for the subtler requests. `SKILL.md` holds the rules: these show them applied. In the calls below, `S` stands for the `session_id` from `start_context_session` and `V` for your latest `selection_version`. Profile names are examples.

## Contents

1. Write something in the user's voice
2. Research with a Search profile
3. Image prompts with an Image profile
4. The selected profile does not fit the task
5. Draw on everything NjectAI knows
6. Recall something from earlier chats
7. Improve a prompt, then run it
8. Save notes
9. Correct or forget a memory
10. Build a profile from this conversation
11. Add to a profile, or fix it
12. Recording questions
13. One profile per client
14. Coding and long tasks

## 1. Write something in the user's voice

"Write a LinkedIn post about our launch." This is the first NjectAI request of the conversation.

1. `start_context_session` with `{ "client_request_id": (unique to this conversation) }`. Keep `S` and `V`.
2. The result names the selected profile: "Brand Voice". `list_context_profiles` with `{ "session_id": S }` shows that it is a Text profile: it fits.
3. `get_inject_context` with `{ "input": "LinkedIn post announcing our product launch", "session_id": S, "expected_version": V }`.
4. Write the post:
   - Open with one line: "Using your Brand Voice profile."
   - Take facts about the business, product and audience from the context.
   - Match the writing sample if the profile has one.
   - Leave a marked slot for facts it lacks, such as `[launch date]`, and list the slots after the draft.

For "make it shorter" or "more casual", edit with the context you already have. For a new topic, fetch again.

## 2. Research with a Search profile

"Research the new EU rules for my industry." "Compare these three vendors."

1. Use the Search profile: selected already, or by the fit rule.
2. `get_inject_context` with the research question.
3. Apply the profile's preferences to your method and your output:
   - **Preferred sources**: search those kinds of sources first, and say when you step outside them.
   - **Preferred format**: a timeline, a table, a brief, as the profile says.
   - **Preferred depth**: how far to go before you stop.
4. If you have a web search tool, keep the user's private details out of the queries unless the question needs them.

## 3. Image prompts with an Image profile

"Make a thumbnail for this video." "Write a Midjourney prompt for our hero image."

1. Use the Image profile: selected already, or by the fit rule.
2. `get_inject_context` with a description of the image wanted.
3. Build the prompt on the profile's visual style, brand colors and style notes, in the form the user's image tool expects. The profile names the tool.
4. If you can generate images yourself, carry the same style details into your own generation request.

## 4. The selected profile does not fit the task

**One clear match.** The session is on "Legal Research" (Search). The user also has "Brand Voice" (Text) and "Thumbnails" (Image), and asks for a sales email.

1. Brand Voice is the only Text profile, so it is the match.
2. `get_inject_context` with `{ "input": (the request), "session_id": S, "expected_version": V, "profile": "Brand Voice" }`. The session stays on Legal Research.
3. Write the email, and open with: "Your selected profile is Legal Research, so I used Brand Voice for this email. Want me to switch this chat to it?"
4. On a yes: `select_context_profile` with `{ "profile": "Brand Voice", "session_id": S, "expected_version": V, "update_account_default": false }`. Keep the new `V`.
5. For the next writing request in this conversation, use Brand Voice again without asking.

**Several candidates.** The user has "Acme Emails", "Birch Emails" and "Cedar Emails" and asks for "a follow-up email to the client". Ask which client before you fetch anything.

**The user switched by hand.** A call returns `SELECTION_CONFLICT` and the session is now on "Thumbnails", while you are writing a post. Adopt the new state and say what you see: "You switched to Thumbnails. For this post I'm staying with Brand Voice." Then call with the new `V` and Brand Voice as a one-call override.

**Skip all of this** when the user named the profile, or when the selected one fits.

## 5. Draw on everything NjectAI knows

"Use everything you know about me to write my speaker bio."

1. `get_inject_context` with `{ "input": "Speaker bio", "session_id": S, "expected_version": V, "context_policy": "profile_plus_personal" }`. The context now includes the account's personal memory beside the profile.
2. A bio is public. Personal memory spans every client and every private chat, so use what belongs in a bio and check anything sensitive with the user before it goes in.

To keep that policy for the rest of the conversation, call `select_context_profile` with the current profile, the same policy and `"update_account_default": false`. Keep the new `V`.

## 6. Recall something from earlier chats

"What did I decide about pricing last month?"

1. `search_memory` with `{ "query": "pricing decision", "limit": 10, "session_id": S, "expected_version": V, "profile": null }`. Personal memory holds the chats captured from the user's AI tools.
2. If that misses, try one other phrasing ("price change", the product's name), or the selected profile when a file or a saved note could hold the answer: the same call without `profile`.
3. Keep the results whose dates fall in the period the user named. The tool has no date filter.
4. Report what you found with its date: "On 3 October you settled on annual billing with a monthly option." When memories disagree, lead with the newest, mention the earlier one, and offer to correct it.
5. If nothing turns up after three searches, say so: "I found nothing about that in your NjectAI memory." Mention that memory holds chats from the time the NjectAI extension was added and switched on.

## 7. Improve a prompt, then run it

"Improve this prompt: write a promo email for our weekend sale."

1. `enhance` with `{ "text": "write a promo email for our weekend sale", "session_id": S, "expected_version": V }`.
2. Show the suggestion in full, in a quote or code block, under a line such as "Here is the improved prompt, built on your Brand Voice profile:".
3. Close with the options: "Use it here, take it to another tool, adjust it, or keep your original?"
4. If they say to run it here, treat the accepted prompt as their request. Ask for the value of any slot in it, such as `[discount terms]`, then write the result. The suggestion already carries the profile's context, so a separate `get_inject_context` call is rarely needed.

If they take it elsewhere or keep the original, you are done.

## 8. Save notes

**A fact.** "Remember that our launch moved to 3 December."

```text
record_episodic_memory
{
  "mode": "explicit",
  "session_id": S,
  "events": [{ "role": "user", "content": "The Project Cedar launch moved to 3 December 2026." }]
}
```

The note keeps the user's meaning and adds the name and the year that keep it clear later. Confirm with the status: "Saved to your NjectAI memory under Brand Voice: 'The Project Cedar launch moved to 3 December 2026.'"

**A passage of yours.** "Save that last paragraph." Send the paragraph word for word with `"role": "assistant"`.

**Several notes.** Send them as separate events in one call, up to 20.

**A note that has nothing to do with the selected profile.** The conversation is on a client's profile and the user says "remember that I prefer morning meetings". Leave `session_id` out, so the note goes to personal memory alone, and say so.

**Another profile.** The note goes to the session's selected profile. If the user names a different one, add it there as a memory block: `update_context_profile` with `{ "profile": "Acme Emails", "memories": [{ "content": (the fact) }] }`. The conversation keeps its own profile.

**"Save this whole conversation."** Propose the handful of points worth keeping as a short list, and save the ones the user confirms, each as a `user` event when it restates what they said or decided. If they still want the full conversation, send the messages in order with their roles, 20 events per call, and tell them how much went in.

**Something sensitive.** If it looks like a password, a key, or a card or ID number, say that memory resurfaces in later prompts across their AI tools, and save only after they confirm.

## 9. Correct or forget a memory

**A fact that changed.** "That's out of date. We launch on 10 December now."

1. The old date came from a `search_memory` result in the selected profile: "The Project Cedar launch moved to 3 December 2026. Dana runs the launch email." Had it come from anywhere else, search for it first.
2. Replace it, and carry over the part that still holds:

```text
update_memory
{
  "old_text": "The Project Cedar launch moved to 3 December 2026.",
  "new_text": "The Project Cedar launch moved to 10 December 2026. Dana runs the launch email.",
  "session_id": S,
  "expected_version": V
}
```

3. Say what changed: "Corrected in your NjectAI memory: Project Cedar now launches on 10 December 2026."

**Something to forget.** "Forget what I said about the Birch account." Search personal memory for it. When several memories mention Birch, show them in short and ask which ones go. Then make one `update_memory` call for each, with `"new_text": ""` and the same `"profile": null` as the search. Confirm: "Done. Those two no longer come up in search or in your context." Someone who wants the data erased for good finds the steps in the Privacy and data guide on NjectAI's website.

**A wrong interview answer.** "My role is wrong, I'm the CEO now." That is an answer in the profile, so change it there: `update_context_profile` with `{ "profile": "Brand Voice", "answers": { "role": "CEO" } }`.

**You notice the contradiction.** The user writes that the team is twelve people, and the saved context says nine. Work with what they just told you and ask once: "Your NjectAI memory still says nine people. Should I correct it?" Make the call on a yes.

## 10. Build a profile from this conversation

"Make a NjectAI profile from this." The conversation planned a monthly investor update. The user pasted last month's update, described the readers and set a few rules.

1. `list_context_profiles`: nothing for this work yet, and the name "Investor Updates" is open.
2. The conversation answers everything the profile needs, so there is nothing to ask. Had the field or the purpose been unclear, ask that one thing.
3. Create it:

```text
create_context_profile
{
  "name": "Investor Updates",
  "type": "text",
  "answers": {
    "goal": "Monthly investor updates",
    "used_for": "work",
    "area": "B2B SaaS",
    "role": "Founder"
  },
  "files": [
    {
      "name": "November update",
      "content": (the update the user pasted, whole),
      "summary": "A past investor update in the user's own words. Shows the structure and the tone."
    }
  ],
  "memories": [
    { "topic": "audience", "content": "The investor updates go to 14 angel investors who know the product well." },
    { "topic": "tone", "content": "Investor updates open with the number that got worse, then say what is being done about it." }
  ]
}
```

4. Report, and offer to use it: "Created Investor Updates, a Text profile: 4 answers, 1 file and 2 facts. Want me to use it in this chat?" On a yes, `select_context_profile` with `{ "profile": "Investor Updates", "session_id": S, "expected_version": V, "update_account_default": false }`. Keep the new `V`.

What stayed out: the edits to today's draft, the suggestions of yours the user did not take up, and a remark about one investor's private life.

**"Interview me for a profile."** Ask what that kind of profile needs, in one message. For a Text profile: what it is for, work or personal, the field and their role, what the company does, who reads the result, how it should sound, and a passage they wrote that sounds right. Create the profile from their answers and skip what they leave out.

**Two jobs in one conversation.** Propose a profile for each, by name, with a line on what it would hold. Create them once the user agrees.

**From earlier chats.** "Make a profile from what I've said about Acme." Look in personal memory with a few `search_memory` calls, show the facts you found as a short list, and create the profile with the ones the user keeps.

## 11. Add to a profile, or fix it

"Add the new brand guidelines to my Acme profile, and call it Acme Marketing."

1. `get_context_profile` with `{ "profile": "Acme" }`. It already holds a file named "Brand guidelines 2025".
2. `update_context_profile` with the profile's current name, the new name and the new file:

```text
update_context_profile
{
  "profile": "Acme",
  "name": "Acme Marketing",
  "files": [
    {
      "name": "Brand guidelines 2026",
      "content": (the guidelines the user pasted, whole),
      "summary": "Acme's brand rules for 2026: voice, words to avoid, colors."
    }
  ]
}
```

3. Say what changed and what is left for them: "Acme is now called Acme Marketing and has the 2026 guidelines. The 2025 file is still in it. Remove that one on your NjectAI dashboard, so the two don't mix."
4. Use the new name from here on.

A single fact goes in as a memory block. A fact that replaces an older one is a correction, as in playbook 9.

## 12. Recording questions

**"Is NjectAI recording this chat?"**

`get_memory_capture_settings`, then answer in plain parts:

- Through this connector, nothing from the chat is saved unless they ask for it: a note, a correction or a profile.
- When you fetch context, search or improve a prompt, the words of that request go to NjectAI to answer it. They stay out of memory.
- The account's automatic recording setting is on or paused, as the tool says. It covers clients that record automatically through the connector.
- The NjectAI Chrome extension is separate. If they are in Chrome with the extension signed in and switched on, it saves the chat on the AI sites it supports.

**"Turn it off." / "Pause recording." / "Turn it back on."**

`set_memory_capture_settings` with `{ "enabled": false }` or `true`. Confirm with the scope: "Automatic recording is now paused for your whole NjectAI account. Notes you ask me to save still go through." Add that chats in the browser are saved by the extension, which has its own Nject switch in its toolbar menu. Someone who wants this chat left out of memory usually needs that switch.

**"Record all my chats from now on."**

Explain that the connector sees only what you send it in a tool call, so other chats are outside its view. This answer needs no tool call, and nothing gets saved. Offer to save specific notes whenever they ask, and point to the Chrome extension for automatic saving on supported sites (the Memory guide in the Docs section).

## 13. One profile per client

Agencies and freelancers often keep a profile for each client.

- Name the client's profile every time you start work for that client.
- For a new client, offer to build the profile from the brief they share (playbook 10).
- When the user moves to another client, switch profiles before you fetch anything, and fetch fresh context after the switch.
- Keep `profile_only` on these conversations. Personal memory spans every client.
- Before you reuse earlier text, check that it was written for the same client.
- For a one-off question about another client, use a one-call override and leave the conversation's profile alone.
- When the request does not say which client, ask.

## 14. Coding and long tasks

In a code editor or a terminal, NjectAI helps with the parts of the work that speak for the user: project docs in their voice, release notes for their audience, product copy, a pitch.

- Open the session when such a task appears. Routine code work needs none of it.
- Fetch once per task and carry what is relevant into each step of it. Opening a new session for each step would cost quota and could land on a different profile.
- Keep the user's private context out of source files, commit messages and logs unless the task is to write it there.
- Build the session's `client_request_id` from the host's conversation or thread ID when there is one. After a context reset, `start_context_session` with that value returns the same session. If the value is lost too, start a new session, check which profile it selected, and restore any choice the user made for this conversation.
