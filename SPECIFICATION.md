# Prevoditelj (Translator): specification.md

Status: **describes the app as built (v5.2.1).** Written after the fact. Treat the current behaviour as what was intended all along.
Revision 3 (1 Dec 2026): flash cards removed; Prevoditelj is now a translator only. Old flash-card data and word-list files cleaned up (v5.1). Revision 4 (19 Dec 2026): Ask a follow-up (v5.2). Revision 5 (28 Dec 2026): newer Claude models (v5.2.1).

This file is committed to a **public** GitHub repo. It must contain no personal information: no names, no home-folder paths, no account names, no keys.

Keeping it current: every change to the app updates the matching section here, as well as the version number and the README version history (Section 9.4).

---

## 1. Purpose

**Prevoditelj** ("translator") is a one-page Croatian ⇄ English translator for a family learning Croatian.

You type or speak Croatian or English and it translates in either direction using Claude. When the input is Croatian it also corrects mistakes and explains cases, endings and gender. It can give example phrases with audio, and it offers pronunciation practice.

Flash cards were part of the app up to v4.1. Since v5.0 they live in a separate, newer app, and Prevoditelj does translation only.

### How it differs from Učitelj
Prevoditelj is **user-driven**: you choose what to translate. Učitelj (a separate app) is the tutor-driven course. The two stay separate.

### Scope
- Croatian is **standard Croatian** (hrvatski standardni jezik): ijekavian, Croatian vocabulary, correct č ć đ š ž.
- No accounts, no server, no saved history. Each device works on its own.
- No flash cards and no vocabulary lists (removed in v5.0, Section 8.2).

---

## 2. Users and Devices

- **Users:** family members, each on their own device. No profiles or logins inside the app.
- **Platform:** Safari on iPhone, iPad and Mac. It can be added to the Home Screen (iOS) or the Dock (Mac) with `icon-180.png`. Other modern browsers should work but aren't the target.
- **Hosting:** GitHub Pages, from the root of the `main` branch of a public repo.
- **API key:** each user types their own Claude API key into Settings on each device (Section 6.1).

---

## 3. Translating

The app is a single screen: the input box, the options, the Translate button and the results below. There are no tabs.

### 3.1 Input
- **One input box with a direction toggle** (Croatian → English or English → Croatian). The box you last typed or spoke in sets the "From" language. **⇅** swaps direction and starts fresh: it clears the text, the results and the practice panel.
- **Diacritic keys** under the box: ⇧ (capitalises the next letter only), č ć đ š ž.
- **Buttons:** 🎤 Speak, 🔊 Listen (Croatian only; there's no Listen for English input), 🗣 Practise saying it, ✕ Clear (text and results).
- **Options:** *Explain cases & gender* (on by default) and *Example phrases* (off by default). Both are remembered.
- **Translate** button; ⌘/Ctrl + Enter also translates. A setting can make it translate automatically after speaking (on by default).
- Every translation goes to Claude. (Up to v4.1 an exact flash-card match was shown without calling Claude; that went with the flash cards.)
- If there's no API key, a banner at the top asks for one and links to Settings.

### 3.2 Claude's answer
Claude replies through a tool (structured output) with:
- `detected_language`: trusted over the box the text was typed in. Croatian typed in the English box is still treated as Croatian.
- `corrected_input` and `corrections` (original, corrected, explanation). **Capitalisation and punctuation are never treated as mistakes.**
- `translation`.
- `croatian_text`: the correct Croatian that the grammar notes describe.
- `grammar` (only when asked for): one entry for each inflecting word (nouns, adjectives, pronouns, numerals, verbs). Each entry has the word, root or dictionary form, part of speech, form (case + number, or tense + person + number), gender, ending, why that form is used (naming the preposition or verb that decides the case), `user_wrote` if the user got that word wrong, and `gender_compare` (the same case for masculine, feminine and neuter).
- `examples` (only when asked for): 2 or 3 Croatian/English phrases.
- `notes`.

### 3.3 Results display
- **Translation** card with 🔊 Listen and 📋 **Copy** (and 🗣 when the translation is Croatian).
- **✏️ Corrected Croatian** card: shown only when the Croatian input had a real correction. A difference only in capitals or punctuation doesn't count. It shows the corrected sentence, then each change as *was → now* with its explanation. **Use this** puts the correction into the input box. It also has 🔊.
- **ℹ️ Worth knowing** card for Claude's notes (ti/Vi, male/female forms, alternatives).
- **Cases, endings & gender** card: one box per word. If the user wrote a word wrongly, it says "You wrote X. The correct form is Y."
- **Example phrases**, each with 🔊 play and 🗣 practise.
- **💬 Ask a follow-up** card, below the other cards (Section 3.4).
- A footer names the Claude model used.
- All text from Claude is shown with `textContent` (Section 9.2).

### 3.4 Ask a follow-up
- A small box at the end of each set of results. The learner types a question about that translation and taps **Ask** (⌘/Ctrl + Enter also works).
- The question goes to Claude with the last result as context: the original text, corrected input, corrections, translation, Croatian text, grammar, examples and notes.
- Claude answers in plain text (no Markdown), in simple English, in standard Croatian with correct diacritics, naming the form and the rule when it explains an ending, and saying so when it isn't sure.
- **One question at a time.** A new question replaces the last answer. There is no chat history and nothing is saved. Clear, ⇅ and a new translation remove the box with the results.
- Uses the model chosen in Settings, with up to 1,500 tokens for the answer. Errors show in the card with the same plain messages as Translate.

---

## 4. Pronunciation Practice

- Opened with 🗣 on the input, on a Croatian translation or on an example phrase. If the input was corrected, the corrected Croatian is the target, and a note says so.
- **Listen first** plays the target. **Say it** records one try. **Start over** resets.
- **Up to 3 tries.** Each try is scored word by word against the target: ✓ matched, ≈ nearly (often a č/ć or š/s difference), ✗ not heard. Silent tries aren't counted.
- The score shows what the speech recogniser heard, so it's a guide, not a judgement on accent.

---

## 5. Voice

### 5.1 Listening (speech recognition)
- Safari's built-in speech recognition: hr-HR for Croatian and en-US for English. It needs a secure (https) address.
- A **microphone bar** at the top always shows the state: green = ready, red pulsing = listening, amber = starting or a hint, red = problem, grey = unavailable. Errors get plain-language hints (e.g. turn on Dictation or Siri, how to allow the microphone).
- **↺ Reset voice** fully restarts the microphone, the recogniser, playback and the practice counter, and keeps the typed text.
- **Watchdogs:** the app resets itself if the microphone hasn't started within 6 seconds, or is still listening after 20 seconds.

### 5.2 Speaking (speech synthesis)
- Safari's speech synthesis, with a Croatian (hr-HR) and an English voice chosen in Settings. Croatian speed: Slow, Relaxed (default) or Normal.
- If no Croatian voice is installed, the app says how to add one on iOS and on the Mac.

---

## 6. Settings and Style

### 6.1 Settings (⚙︎)
- **Claude API key** with *Show key*. Stored only in that browser. Saving can trigger Safari's *Save Password*, so the key can be recovered from iCloud Keychain. **Remove API key from this device** clears it.
- **Claude model** for translation: Sonnet 5.6 (default), Opus 5.6 or Haiku 5.5. A device with an older model saved moves to the current one of the same kind when the app opens.
- **Croatian voice** and **English voice**, with test buttons.
- **Croatian speaking speed.**
- **Translate automatically after speaking.**

### 6.2 Style (🎨)
Six looks, applied straight away and remembered on that device only:

| Style | Look |
|---|---|
| **Classic** (default) | Blue and red; follows the device's light or dark mode |
| **Šahovnica** | Croatian red and white, with flag blue |
| **Jadran** | Adriatic sea blue with a sunset orange |
| **Lavanda** | Soft Hvar lavender purple |
| **Maslina** | Olive green on warm cream |
| **Noć** | Always dark: night blue with gold |

The style is applied before the page draws, so there's no flash of the wrong colours.

---

## 7. Claude Models and Cost

| Use | Model |
|---|---|
| Translation, corrections, grammar, examples | User's choice in Settings (default Sonnet 5.6) |
| Ask a follow-up | The same model |

- Calls go straight from the browser to the Claude Messages API, using the device's key (`anthropic-dangerous-direct-browser-access`). Structured answers come back through a tool. Every request asks for `medium` thinking effort, whichever model is chosen.
- The app makes no other network requests: no word lists are loaded.
- There's no spend meter in the app. The README recommends a monthly spend limit and a separate key in the Claude Console.

---

## 8. Data and Storage

### 8.1 On each device (browser storage)
Everything is kept under keys starting with `prev.`, and read and written defensively, so blocked or private-mode storage can't break the app. It holds the settings, the style, the translation direction and the Translate options. Nothing about what was translated is saved.

Since v5.1, each time the app opens it deletes the data left by the flash-card versions: the card list, the set index, the last tab and the flash-card choices (`prev.cards`, `prev.handouts`, `prev.tab`, `prev.gramV`, `prev.sync` and the `prev.fc…` keys). Nothing else is touched.

### 8.2 Removed in v5.0
The **Flash cards** tab and everything that served it: studying sets, answer checking (on-device and by Claude Haiku), grammar and gender notes on cards, *Classify now*, deleting cards, the Gender menu, the free flash-card lookup on Translate, and loading `handouts.json`. Flash cards now live in a separate, newer app.

The word-list files (`handouts.json`, `make_handouts.py`, `vocab_categories.py`, `tako-lako-all.json`, `prevoditelj-cards.json`) were deleted from the repo in v5.1. The newer flash-card app has its own copies; the old versions remain in the git history.

### 8.3 Removed in v4.0
☆ *Save as flash card* on Translate, *My saved cards*, *Book topic lists*, the old Handout menu, and the iCloud *Load / Save* file.

---

## 9. Technical Conventions

### 9.1 Layout
- `index.html` is the whole app: HTML, CSS and plain JavaScript in one file. **No build tools, no external scripts, no CDN libraries.**
- Other repo files: `icon-180.png`, `README.md`, `CLAUDE.md` and this file. Nothing else.

### 9.2 Safety
- **Rule one, no keys in files.** Before every commit, `git diff --cached | grep -n 'sk-ant'` must find only the placeholder in the Settings key box.
- Claude's replies are shown with `textContent`, never `innerHTML`. `innerHTML` is used only for fixed button icons.
- No Google or Meta services, fonts, analytics or speech APIs.

### 9.3 Language rules for Claude
- Standard Croatian (ijekavian, Croatian vocabulary, correct diacritics).
- Never correct capitalisation or punctuation.

### 9.4 Housekeeping
- **Every change** raises the version under the app name and adds a line to the README version history. The first number is for big changes, the second for smaller ones, and a third (like v3.10.1) for very small additions.
- Update this specification in the same change.

---

## How to work on it (for a new session)
Tell Claude: "Change the Translator: …". Claude reads `CLAUDE.md` and this file, makes the change in `index.html`, raises the version, adds a README version line, updates this file, and runs the key check. The user commits and pushes with GitHub Desktop.
