# Spade — Living RP System

**Spade is a beta SillyTavern extension for long roleplay.** It helps a character stay true to who they are and remember the story after the original messages no longer fit in context.

It is built for people who run long, continuity-heavy RP with a strong model and want to see exactly what the extension adds to the prompt, what it costs in tokens, and which facts the character should or should not reveal.

> **Beta warning:** back up your chats before testing. Spade is aimed at premium models, has not been tested with presets, and should first be tried on a copied or disposable chat.

## What's new in 9.0.0-beta

- **Living Voice** — one manual "Learn the voice" click reads your Description and activated Library files once and saves a voice profile per character: a concrete portrait, fixed anchor lines, a "never would say" list, and example excerpts classified by situation. After that, everything is local: 1–2 excerpts matching the current scene are placed near the reply, a short voice reminder keeps the tone, and local anti-repetition and drift checks push back when replies go generic or repeat gestures. The voice core stays fixed while attitude and feelings can evolve with the story. Nothing enters the prompt before you learn a voice, and no API call is made per reply.
- **Secret-proof compaction** — summary, chapter, and ledger text is filtered per character at injection time: a sentence that would reveal a fact the current character does not know stays out of their prompt, without changing the stored summary. If they learn it later, the sentence returns on its own. Preview lists what was held back. Modes: filter (default), warn only, off. Honest limit: a secret still visible in the chat history is still visible to the model, and a distant paraphrase can slip past keyword detection.
- **Automatic witnesses** — memory extraction is told who actually spoke in a scene vs. who was only mentioned; new facts missing a witness get a ⚠ review badge (add witness / ignore). Mentioned-only characters are never added automatically.
- **One-click leak test** — Memory → "Secrets and summaries (9.0)" runs a synthetic scenario locally, no API, and checks summary filtering, fact filtering, witnesses, preset mode, voice excerpt choice, repetition detection, and job dedupe.
- **Preset mode** (off by default, not yet validated with real presets) — trims Spade's rules down to canon/who-knows-what plus agency so a preset can own style, with the token savings shown.
- **Cheaper jobs** — repeated clicks on an active job reuse it instead of paying again; optional light-model + strong-review mode for simple jobs and memory extraction.
- **Arctic Harbor look** — new light-glass theme with three modes in Settings: new (light glass), light (solid, no blur, for weak phones), and classic (previous look).

## What Spade does

- **Memory with “who knows what”** — facts can carry knowledge boundaries, so a character can remember a secret without automatically revealing it to the wrong person.
- **Context compaction and chapters** — older messages can leave the visible history while summaries and extracted memory keep continuity available.
- **Description** — a short, stable source for who the character is: appearance, temperament, speech, limits, and what changes their mood.
- **Library / Files / Artifacts** — keep style examples, lore, rules, documents, character sheets, and profiles in folders. Reviewed notes, not whole originals, are what normally enter the RP prompt.
- **Profiles** — link a larger character profile to a chat and send it whole or through adaptive excerpt retrieval.
- **Workspace** — a separate backstage chat where you ask Spade to inspect or propose changes to memory, files, Description, profiles, and some settings. Administrative conversation is not treated as story canon.
- **Preview** — inspect the blocks Spade intends to send, their order, and their estimated token cost before blaming the model or guessing what happened.
- **Jobs** — memory updates, file analysis, summaries, and organization run as visible background tasks. Proposals are reviewed before they become active notes or memory.
- **Consequences and pacing guidance** — optional instructions that help actions leave marks and scenes move at a steadier pace.
- **Voice and anti-repetition support** — Description, style examples, profile excerpts, and local repetition checks help the character keep her own speech and manner without turning one repeated gesture or phrase into her whole personality.
- **Portuguese and English** — interface, warnings, diagnostics, and Spade's own AI tasks follow the language selected in Settings. Your chats, cards, and files are not translated.

Spade does **not** replace SillyTavern's RP model. SillyTavern still generates the character's replies. Spade prepares memory, identity, files, summaries, and guidance around that generation.

### Realism and character agency

Spade is also meant to help the character remain a person with a life of their own, not a puppet waiting for the user's next plot instruction. Description, memory, current state, obligations, consequences, and knowledge boundaries give the RP model a basis for the character to be busy, tired, elsewhere, unwilling, or simply unaware of something the user did outside their view.

For example, going to a place does not have to make the character conveniently appear there. She may have stayed home, gone somewhere else, or chosen not to come. Likewise, if the user does something the character did not see and was not told about, the character should not automatically know it just because it appeared in the chat history.

This is guidance, not a guarantee: the RP model still writes the reply, and a weak model or contradictory card/lorebook/preset can ignore it. Spade's job is to keep the relevant identity, state, consequences, and who-knows-what boundaries present after older messages leave context.

The same identity layer helps against voice drift and repetition. In a long chat, a character can slowly become generic, repeat the same gestures, or start speaking like every other character. Spade keeps speech, temperament, style examples, and relationship state available, and its local repetition checks can surface recurring patterns without turning every repeated word into a hard ban. The goal is not to freeze the character: she should still change when the story earns that change, but she should change as herself.

## A short demonstration

In a synthetic 44-message chat, facts and secrets were planted early, memory was extracted, and the chat was compacted to the latest 15 visible messages with a neutral summary containing none of the secrets.

- **Spade on:** 7/8 across four questions, with no secret leaked.
- **Spade off:** 0/4 on the first two questions repeated.
- **Directly comparable questions:** 3/4 on vs. 0/4 off.
- **Preview overhead:** 2,339 tokens + 80 profile tokens; memory itself was 468 tokens and Spade rules were 1,701.

This is a demonstration, not proof that Spade beats every other memory system. Method, scoring, and limitations are in [docs/demo.md](docs/demo.md).

## Who it is for

Spade is most likely to help if you:

- run one long story or character for hundreds of messages;
- care about secrets, promises, debts, injuries, relationships, and who learned what;
- use a premium RP model and want continuity without sending the entire history every turn;
- are willing to review extracted memory and file notes instead of trusting opaque automation;
- want token overhead visible instead of hidden.

It is probably not the right tool if you:

- mainly use short chats;
- expect a cheap or local model to do all extraction and analysis reliably;
- require a specific preset setup — preset compatibility has not been tested;
- want a one-click system with no API key, no review, and no settings;
- need group-chat behavior to be the primary supported path.

## Installation

### Option A: install the extension from GitHub

In SillyTavern, open **Extensions → Install extension** and paste this repository's GitHub URL. The extension files (`manifest.json`, `index.js`, and `style.css`) are at the repository root so SillyTavern can install them directly.

Reload SillyTavern after installation. A floating **♠ Spade** button should appear.

### Option B: manual installation

Copy these three files:

```text
manifest.json
index.js
style.css
```

to:

```text
SillyTavern/data/default-user/extensions/spade-v8/
```

Reload SillyTavern.

Do not leave backup copies of the extension inside `extensions/`. SillyTavern may load both the current version and the backup. Keep backups somewhere else, such as `~/spade-backups/`.

### Optional but recommended: disk storage plugin

Without the server plugin, Spade data lives only in the browser. With it, Library files, memory, Description, settings mirror, and backups can be stored on SillyTavern's disk.

The plugin is **not** installed through SillyTavern's Extensions screen. It is a server plugin and must be placed in the `plugins` folder manually. For a new installation, install the plugin first, restart SillyTavern, and then install the Spade extension above. The extension also works without the plugin, but its data then stays only in the browser.

1. Open [sennaikk5/spade-fs](https://github.com/sennaikk5/spade-fs), choose **Code → Download ZIP**, and extract it.
2. Create this folder if it does not exist:

   ```text
   SillyTavern/plugins/spade-fs/
   ```

3. Copy only `index.js` and `package.json` from the extracted plugin into that folder. The final layout must be:

   ```text
   SillyTavern/plugins/spade-fs/index.js
   SillyTavern/plugins/spade-fs/package.json
   ```

4. In `SillyTavern/config.yaml`, set:

   ```yaml
   enableServerPlugins: true
   ```

5. Restart SillyTavern.
6. The terminal should show:

   ```text
   [spade-fs] v2.3.1 loaded
   ```

Server plugins run with access to your machine. Only install plugins you trust and have inspected. The plugin's terminal and API messages are in English and are designed not to print your full data path, file contents, or API key.

## First setup

1. Open Spade with the floating **♠** button.
2. Open **Settings**.
3. Choose **Language → English** or **Portuguese**. Changing language reloads the page so prompts and labels do not remain mixed.
4. Open **Settings → Models**.
5. Choose the API provider:
   - Leave **API address** empty for **NanoGPT**.
   - For another OpenAI-compatible provider, enter its base address first, for example `https://openrouter.ai/api/v1`.
6. Paste that provider's API key.
7. Set **Model for analyses and jobs** to a model available from that provider.

Only NanoGPT has been tested for Spade's internal tasks. Other OpenAI-compatible providers are experimental: model names, JSON behavior, reasoning parameters, caching, and pricing may differ.

Spade uses **one analysis model** for memory extraction, file analysis, summaries, and Workspace tasks. That model is separate from the RP model selected in SillyTavern, and its calls cost money according to your provider.

The API key stays in the browser's local storage. It is not written to the disk plugin's data folder. Anyone with access to your browser profile or machine should still be treated as able to access local data.

## Quick start

For a first test, use a copied chat or a disposable character.

1. **Description:** open **Description** and write or import a short version of who the character is. Keep it focused; this is sent often. If you import the card description into Spade, empty the duplicated Description field on the SillyTavern card so it is not sent twice.
2. **Memory:** after some RP, open **Memory** and run **Update with AI**. Review the extracted facts. Correct anything wrong, especially who knows each fact.
3. **Preview:** open **Preview** and check the total tokens and each block. This is where you see whether memory, rules, files, or profile excerpts are taking too much room.
4. **Compact:** when the chat gets long, use **Memory → Compact context** or close a chapter. Keep enough recent messages visible for the current scene; 15 is the default used in the demo.
5. **Continue the RP:** generate normally in SillyTavern. Spade injects its prepared blocks; it does not write the character's reply itself.
6. **Workspace:** use the backstage chat when you want to ask what Spade remembers, propose a correction, organize files, or prepare an explicit instruction for the RP.

## How the main screens work

### Home

Shows the current prompt estimate, recent files, active jobs, and shortcuts to Workspace, Library, Memory, Description, Preview, and Jobs.

### Library, Files, and Artifacts

![Spade Library file screen](docs/images/library-file.jpg)

Use folders for style examples, lore, rules, documents, sheets, and profiles.

- Add a text file or attach one in Workspace.
- Run analysis when prompted.
- Review the generated note in **Jobs** or in the file screen.
- Only accepted/active notes should be treated as ready for the RP.
- Originals remain available for inspection; Spade normally sends compact notes instead of dumping whole files into every prompt.

File types help Spade decide how material should be used. A style example, a hard rule, a lore document, and a character profile should not be treated as the same thing.

### Description

![Spade Description screen](docs/images/description.jpg)

Description is the stable identity layer. Good entries are short and behavioral:

- appearance that matters in scene;
- temperament and contradictions;
- how the character speaks;
- boundaries and sensitivities;
- what they know, do not know, or would never say casually;
- what changes their mood.

Do not paste an entire novel, chat log, or world bible here. Put large material in Library files or a profile and let Spade select from it.

### Memory

![Spade Memory and compaction screen](docs/images/memory-and-compaction.jpg)

Memory stores story facts outside the visible chat. Review three things:

1. **Is the fact true?**
2. **Is it still current?**
3. **Who knows it?**

The third question is the difference between remembering a secret and leaking it. If extraction assigns a fact to the wrong persona or character, undo or correct it before continuing.

Memory is associated with the character/chat context. Testing on a separate character/chat should not overwrite another story's memory, but global settings and API costs are still shared.

### Compaction and chapters

These are related, but they are not the same thing:

- **Compact context** is maintenance inside the current chapter. It hides older messages from the active history and keeps a summary plus the recent messages you choose to retain. Use it when the same scene or arc is continuing, but the visible history is getting too large.
- **Close chapter** is a creative boundary. Use it when a major arc, location, relationship phase, or period of the story has ended and the next part should begin as a new chapter. The previous chapter can then be carried as summarized context instead of pretending the whole story is still one continuous scene.

Spade does not call an AI to write the compaction/chapter summary. Export the material, summarize it outside Spade with the model or method you trust, review it, and paste the result back. That keeps this step explicit and avoids a hidden extra API call.

The main controls are:

- **Context limit** — the warning threshold for the prompt/history size.
- **Recent messages kept** — how much of the current scene stays visible after compaction.
- **Chapter summary budget** — how much room summarized chapter context may use.
- **Undo last** — reverses the last compaction/chapter operation if the result is wrong.

Before compacting:

- update memory;
- review important facts and secrets;
- make sure the summary does not erase a promise, injury, debt, relationship change, or unresolved threat;
- keep enough recent messages for the current scene.

After compacting, open Preview and ask a question whose answer was only in the hidden part. That is the fastest sanity check.

### Workspace

Workspace is a backstage assistant, not the character. Use it to:

- ask what is currently remembered;
- propose corrections;
- organize sheets and files;
- inspect originals in pages;
- prepare explicit RP guidance;
- edit lines only when the conversation is linked to the open RP chat and the operation is authorized.

Changes that affect the RP or files should appear as review cards. Read them before applying. Administrative talk in Workspace is not automatically story canon.

### Preview

![Spade Prompt Preview screen](docs/images/prompt-preview.jpg)

Preview shows the intended Spade blocks and estimated tokens. Use it when:

- replies suddenly change voice;
- a secret leaks;
- cost rises;
- a file or profile seems missing;
- you changed language, model, budget, or compaction settings.

Detailed API diagnostics stay collapsed in Preview. Normal successful replies do not produce a large technical warning. If the API really blocks or errors, Spade shows a short message and keeps details available for support.

Preview is an intended-prompt view. It does not prove what a provider ultimately received after SillyTavern, presets, other extensions, and provider-side processing.

### Jobs

Jobs shows queued, running, failed, and reviewable background work. If memory or a file note seems missing, check Jobs before running the same task again. Repeated jobs can cost money and create duplicate proposals.

### Settings

The settings that matter most at first are:

- **Language** — Portuguese or English.
- **Models** — API address, API key, and the one analysis model.
- **Token budget** — overall limit and the RP, Workspace, and Library drawers.
- **Context limit / recent messages kept** — when Spade warns about context and how much recent history survives compaction.
- **Consequences** — off, prompt-guided, or guided plus a manual ledger.
- **Profile / Dossier** — off, hybrid excerpts, or full profile, with token limits.
- **Workspace editing** — apply with review card, ask first, or off.
- **Support and diagnostics** — collapsed technical details for bug reports.

Start with defaults. Change one budget at a time and check Preview after each change.

## Tokens, cost, and cache

Spade adds tokens. The honest question is whether the added blocks replace a much larger repeated history and whether they stay stable enough for provider prompt caching.

In the synthetic demo, Preview showed 2,339 tokens + 80 profile tokens after compaction. Most of that was rules, not memory. Your overhead will differ with Description, files, profile mode, chapter summaries, and settings.

Costs depend on:

- RP model and provider;
- analysis model and how often jobs run;
- prompt size and reply length;
- cache hits and cache lifetime;
- changing models, language, rules, files, or the beginning of the prompt;
- other extensions, lorebooks, cards, and presets.

Do not assume a universal price per reply. Check Preview, your provider usage page, and cache statistics. A warm cache can make a large premium prompt much cheaper; a cold cache or frequent prompt changes can make the same setup expensive.

## Updating

1. Back up your SillyTavern data and Spade data.
2. Replace the extension files with the new version.
3. Replace the server plugin files if the release says the plugin changed.
4. Restart SillyTavern if the plugin changed; otherwise reload the page.
5. Open Preview and confirm the version/settings look right.

Never delete this data folder during an update:

```text
SillyTavern/data/_spade-fs/
```

Keep extension backups outside `extensions/` and plugin backups outside `plugins/`, or SillyTavern may load the old copies too.

## Disabling and uninstalling

To test without Spade, disable the extension in SillyTavern and reload. Your chats remain SillyTavern chats; Spade's injected blocks simply stop being added.

To uninstall:

1. Export or back up anything you want to keep.
2. Disable and remove the `spade-v8` extension folder.
3. Remove `plugins/spade-fs/` if you installed the server plugin.
4. Restart SillyTavern.
5. Delete `data/_spade-fs/` only if you are sure you no longer want Spade's stored files, memory, and backups.

Removing the extension does not automatically delete stored Spade data.

## Privacy and security

- Spade's internal AI tasks send the text needed for that task to the provider you configured.
- Memory extraction, file analysis, summaries, and Workspace conversations can include private RP text and file contents.
- The API key is stored in browser local storage, not in the disk plugin data.
- The optional server plugin stores data on your SillyTavern machine and runs with server-plugin access.
- Diagnostics are designed to avoid raw message bodies, headers, and credentials, but screenshots can still contain private text. Redact before posting.
- Do not paste API keys into chats, issues, screenshots, or bug reports.

## Compatibility and known limits

- **Beta:** expect bugs and breaking changes.
- **Premium-first, not premium-only:** strong instruction-following models may work well, including smaller or cheaper ones, but extraction and analysis quality depend heavily on the analysis model and smaller-model setups are not yet tested.
- **Presets:** not tested. A preset may duplicate, contradict, or reorder Spade's guidance.
- **Providers:** NanoGPT tested for internal tasks; other OpenAI-compatible providers are experimental.
- **Other memory tools:** running several memory/summary systems at once can duplicate facts and waste tokens. Test combinations carefully.
- **Group chats:** not the primary tested path.
- **Language:** Portuguese and English only.
- **Old data:** names or notes created in one language may remain in that language after switching interface language. Spade does not silently translate or rename your data.
- **No guarantee of continuity:** memory extraction can miss, merge, or misattribute facts. Review matters.

## Troubleshooting

### The Spade button does not appear

- Confirm `manifest.json`, `index.js`, and `style.css` are directly inside `data/default-user/extensions/spade-v8/`.
- Reload SillyTavern and check that the extension is enabled.
- Make sure an old backup folder is not also being loaded from `extensions/`.

### I see an old option after updating

- Move extension backups out of `extensions/`.
- Restart SillyTavern.
- Close the old browser tab and open a new one.
- Check the version in Settings → Support and diagnostics.

### Memory update fails

- Check that the API key is filled in.
- Check that **Model for analyses and jobs** is not empty.
- Confirm the model name exists at the selected provider.
- If you changed provider, update both API address and model names.
- Open Preview → API diagnostics for the detailed record.

### The character forgot something

- Check whether memory was updated before compaction.
- Review the fact in Memory and confirm who knows it.
- Open Preview and confirm the memory block is present and within budget.
- Check whether another summary/memory extension is contradicting it.

### A secret leaked

- Open the fact in Memory and check its knowledge boundary.
- Check Description, Library notes, profile excerpts, lorebooks, and card text for copies of the secret without restrictions.
- Reduce duplicated sources; Spade cannot protect a secret that another block freely reveals.

### Costs jumped

- Check Preview for a larger block than expected.
- Look for repeated jobs.
- Check provider cache statistics.
- Avoid changing model, language, rules, or large files in the middle of a cached conversation unless needed.

### Plugin does not connect

- Confirm `enableServerPlugins: true` in `config.yaml`.
- Confirm the plugin is in `SillyTavern/plugins/spade-fs/`.
- Restart SillyTavern and look for `[spade-fs] v2.3.1 loaded` in the terminal.
- Move plugin backups out of `plugins/`.

## Bug reports

Useful reports include:

- Spade version;
- SillyTavern version;
- browser/device and whether SillyTavern runs through Termux;
- RP model/provider and analysis model/provider, without keys;
- language selected in Spade;
- whether the disk plugin is installed;
- exact steps to reproduce;
- screenshot of Preview token blocks if relevant;
- collapsed API diagnostic details if the API failed.

Remove API keys, private chat text, personal file contents, and identifying paths before posting.

## Repository layout

```text
manifest.json                  SillyTavern extension manifest
index.js                       Extension code
style.css                      Extension styles
docs/demo.md                   Synthetic demo method and limits
docs/demo/                     Synthetic demo chat
docs/images/                   README screenshots
```

## Status

Spade 9.0.0-beta is a beta for testers who understand the limits above. Feedback is most useful when it identifies a concrete continuity failure, a confusing first-run step, unexpected token overhead, or a reproducible installation problem.

No license has been granted yet. The repository is public for beta testing and feedback; reuse or redistribution requires the author's permission.
