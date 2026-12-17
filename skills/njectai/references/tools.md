# NjectAI tools reference

Every tool of the NjectAI MCP server, with its arguments, results and limits.

## Contents

- Shared rules
- start_context_session
- list_context_profiles
- get_context_profile
- select_context_profile
- get_inject_context
- search_memory
- enhance
- create_context_profile
- update_context_profile
- record_episodic_memory
- update_memory
- get_memory_capture_settings
- set_memory_capture_settings
- show_profile_dashboard
- Error format

## Shared rules

**Session fields.** Several tools return the session state:

| Field | Meaning |
| --- | --- |
| `session_id` | UUID of this conversation's context session |
| `selected_profile` | The name of the selected profile, or `null` for personal memory |
| `selection_version` | Whole number that goes up with every change of selection |
| `context_policy` | `profile_only`, `profile_plus_personal` or `personal`. `null` while nothing is selected |
| `state` | `active` or `awaiting_selection` |
| `expires_at` | Sessions last 30 days from their last use |

**`session_id` and `expected_version` travel together on the versioned tools.** These are `get_inject_context`, `enhance`, `search_memory`, `update_memory` and `select_context_profile`. There, a call with `session_id` and no `expected_version` fails with `VALIDATION_ERROR`, and so does `expected_version` alone. A stale `expected_version` fails with `SELECTION_CONFLICT`. `list_context_profiles`, `show_profile_dashboard` and `record_episodic_memory` take `session_id` alone. `create_context_profile` and `update_context_profile` take neither: they work on the account, whatever the conversation has selected.

**Two different `client_request_id` arguments.** On `start_context_session` it identifies the conversation's session: one value per conversation, sent again to get the same session back. On `get_inject_context` and `enhance` it is an optional retry key for that single request. Never send the session's value there. Leaving it out is the simple choice.

**Profiles go by name.** A `profile` argument takes the name that `list_context_profiles` shows. Capital letters and extra spaces make no difference. Every name in the list is unique: a profile without a name shows its kind, and a name used twice gets a number, as in "Social Posts (2)". A name that matches nothing fails with `PROFILE_NOT_FOUND`, and the message lists the names the user has. Results also carry numeric profile IDs, kept for older clients. You never need them.

**Context policies.**

| Policy | Reads | Valid with |
| --- | --- | --- |
| `profile_only` | The profile, and personal history tagged to it | A profile. The default when a profile is selected |
| `profile_plus_personal` | The profile and the account's personal memory | A profile |
| `personal` | Personal memory | No profile (`profile: null`) |

A policy that does not match its profile setting fails with `VALIDATION_ERROR`.

**One-call overrides.** On `get_inject_context`, `enhance`, `search_memory` and `update_memory`, a `profile` argument applies to that call alone. The session and the account default stay as they were. The result reports `context_status: "override"`.

**`context_status` values.** `session`: the session's selection was used. `override`: a one-call `profile` or `context_policy` was used. `legacy`: the call had no session. `replay`: a repeated `client_request_id` returned its original binding.

**Scopes.** The connector grants `mcp` (connect and read) and `mcp:write` (tools that store data or record which profile a reply used). A call without the needed scope fails with `INSUFFICIENT_SCOPE`.

**Plan.** `get_inject_context`, `search_memory`, `enhance`, `create_context_profile`, `update_context_profile`, `record_episodic_memory` and `update_memory` need an active NjectAI plan. A trial counts. The other tools work on any connected account.

## start_context_session

Opens the conversation's context session, or returns the existing one. Call it once, when the conversation first needs NjectAI.

| Argument | Required | Notes |
| --- | --- | --- |
| `client_request_id` | Yes | 8 to 128 characters from `A-Z a-z 0-9 . _ : -`. Generate one per conversation (a random UUID). The same value returns the same session |
| `profile` | No | The profile to start on. Leave out to start from the account's selected profile. `null` starts on personal memory |
| `context_policy` | No | See the policies above |

Returns the session fields plus `warnings`.

How the starting profile is chosen when you leave `profile` out:

1. The account's default profile.
2. With no default: the profile from the user's last conversation. A warning says so.
3. With neither: the user's only usable profile, if they have exactly one. A warning says so.
4. Otherwise the session starts in `awaiting_selection`.

If the account's default can no longer be used (deleted, or waiting for the plan to start), the session starts in `awaiting_selection` and a warning explains why.

The session belongs to the account, the connected client and the `client_request_id`. Sessions of other conversations and other clients are never changed by this one.

## list_context_profiles

Lists the user's profiles. Use it to learn names, to let the user choose, and to see what is selected.

| Argument | Required | Notes |
| --- | --- | --- |
| `session_id` | No | Adds this conversation's session state to the result |
| `limit` | No | 1 to 50, default 20 |
| `cursor` | No | `next_cursor` from the previous page |

Returns:

- `profiles[]`, each with:
  - `name`, `type` (`text`, `image` or `search`), `label` (the kind in words)
  - `status`: `active` or `pending_payment`
  - `selectable` and `reason`: whether the profile can be used now, and why when it cannot
  - `account_default`: `true` on the account's default profile
  - `template_key`: set on ready-made template profiles
  - `attachments` and `links`: counts as `total`, `active`, `pending_payment`
- `account_default_profile`: its name, or `null`
- `session` when you passed `session_id`
- `next_cursor`, or `null` on the last page

An empty list means the user has no profile yet.

## get_context_profile

Shows one profile in detail. Use it when the user wants to preview a profile, when you need to tell two similar profiles apart, and before you change one.

| Argument | Required | Notes |
| --- | --- | --- |
| `profile` | Yes | The profile's name |

Returns:

- `profile`: `name`, `type`, `label`, `status`, `template_key`, `answers`, `created_at`, `updated_at`
- `context_preview`: the answers as readable text
- `attachments[]`: `file_name`, `description`, `summary`, `status`
- `links[]`: the link's address, `type`, `title`, `domain`, `description`, `status`
- `readiness`: `selectable`, `reason`, and the same source counts as the list

`answers` uses the field names that `create_context_profile` takes. Two more can appear: `company_link` and `notes` (the user's own notes). Both are set on NjectAI's website.

Files and links come back as summaries, and facts saved as memory blocks are not listed. All of that reaches you through `get_inject_context` and `search_memory`.

## select_context_profile

Switches the conversation's profile. It affects later requests. Earlier replies keep the profile they were written with.

| Argument | Required | Notes |
| --- | --- | --- |
| `session_id` | Yes | |
| `profile` | Yes | The profile's name, or `null` for personal memory |
| `expected_version` | Yes | Your latest `selection_version` |
| `context_policy` | No | With a profile, each switch goes back to `profile_only` unless you ask for `profile_plus_personal`. With `null`, the policy is `personal` |
| `update_account_default` | No | Default `true`: the selection also becomes the account's selection for new conversations and for the NjectAI browser extension. Pass `false` to change this conversation alone |

Returns the session fields, with `selection_version` one higher and `state: "active"`, plus `account_default_profile`.

With `profile: null` and the default `update_account_default`, the account ends up with no selected profile at all. Pass `false` when the user wants personal memory for this conversation only.

## get_inject_context

Returns the saved context that fits a request: profile answers, summaries, knowledge, memory, links and files. It reads and returns data. It does not rewrite or run the request.

| Argument | Required | Notes |
| --- | --- | --- |
| `input` | Yes | 1 to 10,000 characters. The request the context is for |
| `session_id` | No | Use the conversation's selection |
| `expected_version` | With `session_id` | Your latest `selection_version` |
| `profile` | No | One-call override. `null` reads personal memory |
| `context_policy` | No | One-call policy |
| `max_chars` | No | 500 to 16,000, default 12,000. The size of the context you get back |
| `client_request_id` | No | See the note below |

Returns:

- `context`: the text to use as reference data. An empty string means nothing saved matched
- `sources[]`: what went into it. Each has `type`, `scope` (`personal` or `profile`), `title`, `truncated`, and sometimes an address or an internal `id`. Types: `profile_answers`, `profile_summary`, `profile_knowledge`, `profile_memory`, `personal_summary`, `personal_memory`, `link`, `file`
- `truncated`: `true` when the context was cut to fit `max_chars`
- `warnings[]`: a source was cut, a source was temporarily unavailable, or nothing was found
- Attribution: `resolved_profile` (the name of the profile used, or `null`), `context_policy`, `session_id`, `selection_version`, `turn_id`, `context_status`

The result is a selection. More can be saved than it holds, and `search_memory` finds the rest.

Without `session_id` and `profile`, the call uses the account's selected profile.

**About `client_request_id` on this tool and on `enhance`.** It is an optional retry key: a retry with the same value returns the original profile binding (`context_status: "replay"`). If you use it, generate a new value for each request, different from the session's. Reusing a value for a different request fails with `VALIDATION_ERROR`. Leaving it out is fine.

## search_memory

Searches saved memory for a query.

| Argument | Required | Notes |
| --- | --- | --- |
| `query` | Yes | 1 to 2,000 characters |
| `limit` | No | 1 to 20, default 5 |
| `session_id` | No | Search the memory of the conversation's selected profile |
| `expected_version` | With `session_id` | Your latest `selection_version` |
| `profile` | No | One-call override: that profile's memory, including its files. `null` searches personal memory |

Returns `memories[]`, each with `content`, `type`, `created_at` (may be `null`) and sometimes `role`, plus `resolved_profile`, `session_id`, `selection_version` and `context_status`.

Scope rules:

- With `session_id` and `expected_version`: the selected profile's memory. If the session is on personal memory, personal memory.
- With `profile: null` added: personal memory. Chats captured from the user's AI tools are stored here.
- With neither `session_id` nor `profile`: personal memory.

Notes on results:

- The tool has no date filter and no source filter. Put a time frame in the query when it helps, and read `created_at` yourself.
- `type` labels the kind of memory. `episodic` is something said or saved at a point in time. `semantic` is a standing fact, such as a profile's interview answers.
- `role` says whose text it is, when known: `user` for the user's words, `assistant` for an AI answer, `external` for a document.
- A long memory is cut after 800 characters and then ends in "…".
- A result does not say which AI tool a chat came from.
- The default of 5 results suits a precise lookup. Ask for 10 or more when the user wants to recall a topic.

## enhance

Rewrites a draft prompt into a clearer, more specific one, using the profile's context. The result is a suggestion. Nothing is sent anywhere.

| Argument | Required | Notes |
| --- | --- | --- |
| `text` | Yes | 1 to 3,000 characters. The draft, as the user wrote it |
| `session_id` | No | Use the conversation's selection |
| `expected_version` | With `session_id` | Your latest `selection_version` |
| `profile` | No | One-call override. `null` uses personal memory |
| `context_policy` | No | One-call policy |
| `client_request_id` | No | For safe retries, as on `get_inject_context` |

Returns `suggestion` (the rewritten prompt), the attribution fields and `warnings[]`.

## create_context_profile

Makes a new profile from what the user told you. Call it when the user asks for one.

| Argument | Required | Notes |
| --- | --- | --- |
| `name` | Yes | One to four words, at most 40 characters. It has to differ from the names the user already has |
| `type` | Yes | `text` for writing, `search` for research, `image` for image prompts |
| `answers` | Yes | The interview answers, below |
| `files` | No | Up to 10 documents to keep whole |
| `files[].name` | Yes | The name the user will see, up to 120 characters |
| `files[].content` | Yes | The document as Markdown or plain text, up to 100,000 characters |
| `files[].summary` | No | One or two sentences on what it holds, up to 1,000 characters. Send it: `get_context_profile` shows it, and it helps later requests |
| `memories` | No | Up to 50 memory blocks |
| `memories[].content` | Yes | One fact, preference, decision or rule that makes sense alone, up to 10,000 characters |
| `memories[].topic` | No | A short tag such as "audience", "tone" or "product", up to 60 characters |

Files and memory blocks together hold at most 300,000 characters per call. Add the rest with `update_context_profile`.

**`answers` by kind.** Send only the fields of the profile's kind: a field of another kind is refused.

| Kind | Required | Optional |
| --- | --- | --- |
| `text` | `goal`, `area` (the field or industry, or the part of life), `used_for` (`work` or `personal`) | `role` (for work), `company_description` |
| `search` | `goal` | `format`, `sources` (a list of up to 3 kinds of source), `depth` |
| `image` | `goal` | `tool`, `look` (the visual style), `style_notes` (colors, fonts, rules) |

`goal` is what the profile is for, such as "Investor updates" or "Competitor research". `company_description` and `style_notes` take up to 2,000 characters, every other answer up to 255. Audience and tone have no field of their own: save them as memory blocks.

Returns `profile` (its name), `type`, `status`, `files_saved[]` (the file names) and `memories_saved` (a count).

Notes:

- The new profile is not selected. Offer to use it here, then call `select_context_profile`.
- What you send is stored as it is. No AI model rewrites it.
- Links to web pages cannot be added through this tool. A link the user mentioned can go into a memory block as a fact. For NjectAI to read the page, they add it in the interview on NjectAI's website.
- The profile is saved before its files and memory blocks. If the call fails halfway and a retry says the name already exists, the profile is there: look at it with `get_context_profile` and add what is missing with `update_context_profile`.

## update_context_profile

Changes one of the user's profiles. Call `get_context_profile` first, so you send only what changes.

| Argument | Required | Notes |
| --- | --- | --- |
| `profile` | Yes | The profile's current name |
| `name` | No | A new name, with the same rules as above |
| `answers` | No | Only the answers that change. The others stay as they are |
| `files` | No | Documents to add. Existing files stay, and a profile holds at most 10 |
| `memories` | No | Memory blocks to add. Leave out what the profile already holds |

Send at least one of `name`, `answers`, `files` and `memories`. The limits and the result are the same as on `create_context_profile`.

Notes:

- The tool adds and replaces. It removes nothing: the user removes files and deletes profiles on the dashboard.
- To correct a fact in the profile's memory, use `update_memory`. Adding a second version leaves both in place.
- A profile's kind cannot change. For another kind of work, make a new profile.
- The name and the answers are applied before the files and memory blocks. After a failed update, read the profile again before you retry.
- Template profiles are read-only.

## record_episodic_memory

Saves a note to the user's long-term memory. Call it only for content the user explicitly asked to save.

| Argument | Required | Notes |
| --- | --- | --- |
| `events` | Yes | 1 to 20 items |
| `events[].role` | Yes | `user` or `assistant`: who originally wrote the content |
| `events[].content` | Yes | The chosen note or excerpt. Up to 10,000 characters for `user`, 50,000 for `assistant` |
| `events[].conversation_id` | No | The host's conversation ID, when you know it |
| `events[].model` | No | The model's name |
| `session_id` | No | Tags the note with the session's selected profile, and adds a `user` note to that profile's own memory. Without it, the note goes to personal memory alone |
| `mode` | Pass it | Always `explicit` for a save the user asked for |

This tool takes `session_id` without `expected_version`, and it has no profile argument: the profile always comes from the session. To put a fact in another profile, add it there as a memory block with `update_context_profile`.

One call carries at most 300,000 characters across its events. Split a larger save into several calls.

Returns:

- `results[]`: one per event, with `role` and `status`
- `saved_count`
- `profile`: the name of the profile the notes were tagged with, or `null`
- `capture_paused`: `true` only when an `automatic` call was skipped. Explicit saves ignore the pause, so expect `false`

Statuses:

| Status | Meaning |
| --- | --- |
| `saved` | NjectAI has it. It becomes searchable within moments |
| `partial` | Only part of the text was accepted. Tell the user, and offer to send it again in smaller pieces |
| `duplicate` | The same text was saved in the last few minutes |
| `dropped` | Memory could not take it right now. When every event is dropped, the call fails with `UPSTREAM_UNAVAILABLE` |
| `paused` | Skipped because automatic recording is paused. This applies to `automatic` mode only: explicit saves go through while paused |

The `automatic` mode exists for clients with their own, separately authorized capture. A model never uses it.

A session that is still `awaiting_selection` saves to personal memory.

## update_memory

Replaces one saved memory with a corrected one, or forgets it. Call it when the user says a memory is wrong, out of date or unwanted.

| Argument | Required | Notes |
| --- | --- | --- |
| `old_text` | Yes | An exact quote from the memory, 3 to 2,000 characters, as `search_memory` showed it |
| `new_text` | Yes | The corrected memory, up to 10,000 characters. An empty string forgets the memory |
| `session_id` | No | Look in the memory of the conversation's selected profile |
| `expected_version` | With `session_id` | Your latest `selection_version` |
| `profile` | No | One-call override: look in that profile's memory. `null` looks in personal memory |

With neither `session_id` nor `profile`, the tool looks in personal memory.

Returns `status` (`updated` or `forgotten`), `old_memory` (the start of the memory that was replaced), `resolved_profile`, `session_id`, `selection_version` and `context_status`.

Notes:

- **The whole memory is replaced**, including the words you did not quote. Write `new_text` to stand alone, with everything that still holds. When a result ends in "…", you see only its start: replacing it drops the rest, so offer to save the right fact as a note instead.
- **The quote has to match one memory.** When several hold it, the call fails with `VALIDATION_ERROR` and lists up to three of them: quote more of the right one. When none holds it, the call fails with `NOT_FOUND` and lists the closest ones.
- The old memory stops coming up in search and in context. A profile summary written earlier can mention it until NjectAI rebuilds it.
- Keep a profile's interview out of this tool. It is one memory that begins "Text profile interview", "Image profile interview" or "Search profile interview", and replacing it would hide every answer. Change answers with `update_context_profile`.
- Some clients mark this call as one that changes or removes data, and ask the user to approve it.

## get_memory_capture_settings

Takes no arguments. Returns `enabled` and `paused_at`: whether automatic recording by connected clients is on for this account.

## set_memory_capture_settings

| Argument | Required | Notes |
| --- | --- | --- |
| `enabled` | Yes | `false` pauses automatic recording, `true` resumes it |

Returns `enabled` and `paused_at`. Call it only when the user asks. Saves the user requests still work while recording is paused. The setting gives no access to other chats.

## show_profile_dashboard

Shows the user's NjectAI dashboard. Clients that support interactive tool results render a card where the user can switch the conversation's profile and pause recording. Other clients return the same data as text and JSON.

| Argument | Required | Notes |
| --- | --- | --- |
| `session_id` | No | Shows this conversation's selection |
| `profiles` | No | 1 to 50 names, to show only those profiles |

Returns:

- `profiles[]` and `account_default_profile`, as in `list_context_profiles`
- `session` when you passed `session_id`
- `access`: `can_use_features`, `access_source` and `expires_at`. Sources `subscription` and `trial` are what they say, `none` means no active plan, and any other value means access is active on the account. `expires_at` is set when access has an end date
- `capture_summary`: `enabled` and `paused_at`

A change the user makes inside the card raises the session's `selection_version`. Your next call may return `SELECTION_CONFLICT`: adopt the state it carries.

## Error format

A failed call has `isError: true`, a readable message, and a JSON block:

```json
{
  "error": {
    "code": "SELECTION_CONFLICT",
    "message": "The session selection changed (now version 3). Re-read the current state and retry with the new expected_version.",
    "current_state": {
      "session_id": "...",
      "selected_profile": "Brand Voice",
      "selection_version": 3,
      "context_policy": "profile_only",
      "state": "active",
      "expires_at": "..."
    },
    "retryable": false,
    "request_id": "..."
  }
}
```

- `code`: one of `AUTH_REQUIRED`, `INSUFFICIENT_SCOPE`, `ACCESS_REQUIRED`, `PROFILE_NOT_FOUND`, `PROFILE_UNAVAILABLE`, `SESSION_NOT_FOUND`, `SELECTION_CONFLICT`, `SELECTION_REQUIRED`, `NOT_FOUND`, `VALIDATION_ERROR`, `RATE_LIMITED`, `UPSTREAM_UNAVAILABLE`, `INTERNAL_ERROR`
- `retryable`: `true` for `RATE_LIMITED` and `UPSTREAM_UNAVAILABLE`
- `retry_after_ms`: present on `RATE_LIMITED`
- `current_state`: present on `SELECTION_CONFLICT` and `SELECTION_REQUIRED`
- `candidates`: present when `update_memory` could not settle on one memory. It holds the start of up to three
- `request_id`: identifies the call for NjectAI support

Arguments that break a tool's schema (a value out of range, a text over its size limit) are refused before the tool runs. That error is a plain "Invalid arguments" message naming the field, without this JSON object.

`troubleshooting.md` says what to do for each code.
