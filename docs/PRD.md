# Visual Reaction Finder — Product Requirements Document

| | |
|---|---|
| **Version** | 1.0 draft — for approval |
| **Date** | 2026-12-16 |
| **Status** | Awaiting user approval. No implementation before approval. |
| **Source** | Product discovery sessions (Categories A–M); see `docs/discovery-notes.md` |
| **Primary platform** | Android (reaction-only custom keyboard) |

Legend: ✅ confirmed by the user · 🔶 assumption (needs validation) · ⚠️ risk / platform limit · ⏭️ after v1

---

## Contents

1. [Product summary](#1-product-summary)
2. [Problem statement](#2-problem-statement)
3. [User personas and usage scenarios](#3-user-personas-and-usage-scenarios)
4. [Functional requirements](#4-functional-requirements)
5. [Non-functional requirements](#5-non-functional-requirements)
6. [Emotion taxonomy and navigation hierarchy](#6-emotion-taxonomy-and-navigation-hierarchy)
7. [Tamil–English content strategy](#7-tamilenglish-content-strategy)
8. [Keyboard UX flows](#8-keyboard-ux-flows)
9. [Wireframe descriptions](#9-wireframe-descriptions)
10. [Technical architecture](#10-technical-architecture)
11. [Cross-platform feasibility](#11-cross-platform-feasibility)
12. [External API and integration assessment](#12-external-api-and-integration-assessment)
13. [Privacy and security](#13-privacy-and-security)
14. [MVP feature list](#14-mvp-feature-list)
15. [Development roadmap](#15-development-roadmap)
16. [Testing strategy](#16-testing-strategy)
17. [Acceptance criteria](#17-acceptance-criteria)
18. [Technical risks and mitigations](#18-technical-risks-and-mitigations)
19. [Open items and assumptions register](#19-open-items-and-assumptions-register)

---

## 1. Product summary

**Visual Reaction Finder** is an Android keyboard that helps the user find the right emoji,
sticker or GIF by **pointing at a feeling instead of typing a word**. The user switches to it
from their normal keyboard (Gboard), taps a feeling, taps a shade of that feeling, and sends
a matching emoji, sticker or GIF into WhatsApp or Instagram.

It is a personal, zero-cost tool: no ads, no paid services, no store fees, and it never reads
the user's conversations.

---

## 2. Problem statement

> When chatting on WhatsApp, the user knows exactly what reaction they want and recognises it
> instantly when they see it, but finding it takes too long because every emoji, sticker and
> GIF tool requires typing a search word first — and the words the user has (Tamil words like
> *nakkal*, film dialogues like *"Enna koduma Saravanan idhu"*, or precise English like
> *"sarcastic"*) don't match the broad English tags content services use (*laugh*, *lol*).
> As a result the user settles for a close-enough reaction, scrolls through what they already
> have, or gives up and types text.

Key insights from discovery:

| # | Insight | Evidence |
|---|---|---|
| I-1 | The problem is a **vocabulary mismatch**, not a lack of words. | The user usually has a Tamil word, a dialogue, or an English word that search misreads. |
| I-2 | **Recognition beats recall** — for faces *and* for words. | The user reads English labels comfortably (chose English tile labels) but can't produce the phrase. |
| I-3 | The user thinks **feeling-first**. | Card-sort tests: picked *Laughing* for a sarcastic laugh and *Awkward* for "pretending all is normal". |
| I-4 | The pain is in **discovery**, equally across emoji, stickers and GIFs. | All three rated equally frustrating. |
| I-5 | **Speed matters**: reactions are time-sensitive in group banter. | Target: under ~5 seconds, ~3 taps. |

---

## 3. User personas and usage scenarios

### Persona P1 — The primary user (v1)

| | |
|---|---|
| **Who** | Tamil–English bilingual; writes Tamil in **Tanglish** (Latin letters). |
| **Apps** | WhatsApp (main), Instagram DMs. |
| **Chats** | Friends-group banter, one-on-one casual chats, family groups. Not work. |
| **Phone** | Xiaomi / Redmi / POCO, Android 14+, HyperOS. Two-handed, portrait. |
| **Usage** | A few times a day. |
| **Strengths** | Recognises the right face, gesture, caption or scene instantly; reads English. |
| **Frustrations** | Can't turn a nuanced feeling into a search word; settles for 😂 when they meant "sarcastic laugh". |
| **Constraints** | Zero cost; no ads; no data leaving the phone beyond GIF search words. |

### Persona P2 — Friends & family (future, ⏭️)

Same cultural context; may be less comfortable reading English. Served later by a
**Tanglish label option** (labels are already stored in the data). Distributed via the free
Android hobbyist developer account (up to 20 devices; reportedly 50 since Nov 2026).

### Usage scenarios (from the user's own examples)

| ID | Situation | Path in the Reaction Finder |
|---|---|---|
| S1 | A friend says "I'll start the gym from Monday" for the 10th time. | Laughing → Sarcastic laugh → 😏 / GIF |
| S2 | Someone says something ridiculous in the group. | Laughing → At a silly statement |
| S3 | Trying hard not to laugh at a serious moment. | Laughing → Holding back a laugh |
| S4 | Shocked and speechless at news. | Shocked → Speechless |
| S5 | Disbelief at what someone said. | Shocked → Disbelief (also under Judging) — or Dialogues → *Enna koduma Saravanan idhu* |
| S6 | Sent a message to the wrong group; acting normal. | Awkward → Acting normal |
| S7 | Silently judging someone's choice. | Judging → Silent judging |
| S8 | Excited but can't show it. | Excited → Bottled-up excitement |
| S9 | Disappointed but won't say anything. | Let down → Quiet disappointment |
| S10 | Reusing yesterday's favourite reaction. | Recent row → 1 tap |
| S11 | Knows the Tanglish word ("nakkal"). | Search → "nakkal" → pick suggestion |

---

## 4. Functional requirements

Priority: **M** = must (v1), **S** = should (v1 if time allows), **L** = later (⏭️).

### 4.1 Keyboard and switching

| ID | Requirement | Pri |
|---|---|---|
| FR-1 | The app provides an Android input method ("Reaction Finder") that the user enables alongside their normal keyboard. It is a **reaction-only** keyboard: no general typing layout. | M |
| FR-2 | The user enters the Reaction Finder via the system keyboard-switch control (e.g. Gboard's globe key). | M |
| FR-3 | A **Return to typing** button switches back to the previous keyboard instantly. | M |
| FR-4 | The Reaction Finder is ~15–20% taller than a standard keyboard so the 16-tile first screen fits without scrolling. | M |
| FR-5 | Portrait layout optimised for two-handed use. Landscape just needs to stay usable (scrollable); no dedicated layout. | M |
| FR-6 | In-keyboard **Back** button and a **breadcrumb** (e.g. *Laughing › Sarcastic laugh*); tapping a breadcrumb segment jumps to that level. | M |

### 4.2 Navigation and taxonomy

| ID | Requirement | Pri |
|---|---|---|
| FR-10 | **Home screen**: a Recent row plus a **4 × 4 grid of 16 feelings** (emoji + English label), including the Dialogues tile. | M |
| FR-11 | **Shade screen**: tapping a feeling shows up to 12 shades in a **4 × 3 grid**. Shade tiles show a representative image (see FR-12) and an English label. | M |
| FR-12 | Shade tile image: a still from the top online result for that shade, cached on the phone; until loaded or when offline, the shade's emoji is shown. 🔶 (subject to GIPHY terms on caching, see R-8) | S |
| FR-13 | Optional **level 3** for shades the taxonomy marks as too broad (same 4 × 3 grid). | M |
| FR-14 | Taxonomy is a **polyhierarchy**: one reaction can appear under several feelings (e.g. *Disbelief* under Shocked and Judging); mixed emotions are listed under each feeling. | M |
| FR-15 | **"Close, not quite"** button on the results screen shows 4–8 similar reactions (curated `similar` links), each one tap away. | M |
| FR-16 | **Dialogues tile**: lists Tamil film/meme dialogues; each leads to the results of the reaction it maps to (e.g. *Enna koduma Saravanan idhu* → Disbelief), with the dialogue shown as the results header. | M |
| FR-17 | All taxonomy content (feelings, shades, labels, aliases, emoji, search queries, similar links) lives in a **structured data file**, not in UI code. | M |

### 4.3 Results and insertion

| ID | Requirement | Pri |
|---|---|---|
| FR-20 | **Results screen**: a row of matching emoji at the top, then **Stickers | GIFs** tabs. | M |
| FR-21 | **Emoji: tap inserts** the emoji into the message box; the Reaction Finder **stays open**. | M |
| FR-22 | **Emoji: long-press shows its meaning** (e.g. 🙃 = sarcastic "fine, whatever"). | M |
| FR-23 | **GIFs and stickers always animate** in the results grid. | M |
| FR-24 | **GIF/sticker: tap inserts** into the chat via Android's keyboard image-insertion mechanism; **long-press opens a larger preview** with an Insert button. | M |
| FR-25 | After inserting a GIF or sticker the Reaction Finder **stays on the same results**. | M |
| FR-26 | If the focused app does not accept GIFs/stickers from keyboards, tapping one offers **Share instead**, which opens Android's share sheet with the file. | M |
| FR-27 | Results are fetched with the shade's curated hidden English queries (several per shade, merged and de-duplicated). | M |
| FR-28 | GIPHY attribution ("Powered by GIPHY") is shown on the Stickers/GIFs area. | M |
| FR-29 | Content rating parameter defaults to **PG-13**, changeable in settings. 🔶 | S |

### 4.4 Recent and history

| ID | Requirement | Pri |
|---|---|---|
| FR-30 | **Recent row** on the home screen: the last ~12 sent items (emoji, stickers, GIFs), horizontally scrollable; **tap re-inserts** in one tap; long-press shows which reaction it came from. 🔶 | M |
| FR-31 | Settings option to **clear Recent**. | M |
| FR-32 | Past picks shown first per reaction. | L ⏭️ |
| FR-33 | Pinned favourites with their own tab. | L ⏭️ |
| FR-34 | Trending tab. | L ⏭️ |

### 4.5 Search (optional shortcut)

| ID | Requirement | Pri |
|---|---|---|
| FR-40 | A **Search** button opens a search field with a compact built-in A–Z keyboard (Android does not let one keyboard type into another keyboard's field). | M |
| FR-41 | Search matches **English labels, Tanglish aliases and dialogue names** with fuzzy matching for Tanglish spelling variants (e.g. *nakkal / nakal / nakkel*). | M |
| FR-42 | Search shows reaction **suggestions** (e.g. *Laughing › Sarcastic laugh*), not raw GIFs; tapping one opens its results. | M |
| FR-43 | If no reaction matches, offer "Search GIFs for '…'" as a direct provider search. | S |
| FR-44 | User-added words/slang attached to reactions. | L ⏭️ |

### 4.6 Settings and onboarding (companion app screen)

| ID | Requirement | Pri |
|---|---|---|
| FR-50 | First-run setup: enable keyboard → explain Android's standard keyboard-privacy warning → paste GIPHY key (optional; without it, emoji still work) → try-it test field. | M |
| FR-51 | **GIPHY key** pasted in settings; validated with a test request; stored privately on the phone. | M |
| FR-52 | Toggles: slide transitions, tap vibration, tile press highlight (all on by default). | M |
| FR-53 | Theme follows the phone's light/dark setting. | M |
| FR-54 | Xiaomi/HyperOS tips (install from unknown sources, keyboard enabling, battery settings if needed). | S |
| FR-55 | Local diagnostic log the user can choose to share manually. | S |

### 4.7 Explicitly out of scope for v1

Typing keyboard · importing the user's own WhatsApp stickers · setting WhatsApp long-press
reactions · occasions tile (greetings, festivals) · user-added words · Tanglish/Tamil-script
labels · Tamil film content library · learning/favourites/trending · AI features ·
Windows and iPhone versions · Play Store distribution · analytics or crash reporting.

---

## 5. Non-functional requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-1 | Speed | Keyboard panel visible ≤ 300 ms after switching in (warm start). |
| NFR-2 | Speed | Level-to-level transition ≤ 150 ms; navigation never waits on the network. |
| NFR-3 | Speed | First GIF results visible ≤ 1.5 s on a typical 4G connection; placeholders shown immediately. |
| NFR-4 | Speed | Any reaction in the taxonomy reachable in ≤ 3 taps from home (≤ 4 for level-3 shades), plus 1 tap to switch in. |
| NFR-5 | Offline | Home, shades, emoji, Recent emoji, search and dialogues work fully offline. Only GIF/sticker results need the internet. |
| NFR-6 | Cost | Zero running cost: no servers, no paid APIs; GIPHY usage stays within the free beta key (100 calls/hour). |
| NFR-7 | Network budget | ≤ 2 provider calls per results screen visit (one per tab, lazily); results cached in memory for the session. |
| NFR-8 | Storage | Media cache capped (default 50 MB), automatically evicted. |
| NFR-9 | Size | Install file under ~15 MB. |
| NFR-10 | Privacy | See section 13. The keyboard never reads text from the chat. |
| NFR-11 | Accessibility | Touch targets ≥ 48 dp; every tile has a spoken label for TalkBack; contrast meets WCAG AA in light and dark themes. |
| NFR-12 | Compatibility | Android 8.0+ (API 26) supported; primary target Android 14+ on Xiaomi HyperOS. |
| NFR-13 | Extensibility | New feelings, shades, dialogues and languages are added by editing data, with no UI code changes. |
| NFR-14 | Maintainability | Platform-independent core (taxonomy, search, provider interface) separated from Android code. |
| NFR-15 | Reliability | Provider errors, missing key, rate limits and offline states all show clear, non-blocking messages; emoji always work. |

---

## 6. Emotion taxonomy and navigation hierarchy

### 6.1 Structure

```
Home (4 × 4: 16 feelings)
 └─ Feeling (4 × 3: up to 12 shades)
     └─ [optional] Shade group (4 × 3: up to 12 sub-shades)
         └─ Results: emoji row + Stickers | GIFs
```

- **Polyhierarchy**: a shade has one *primary* parent (where it is defined) and any number of
  *additional* parents (where it also appears).
- **Similar links** power "Close, not quite".
- Capacity: 16 × 12 = 192 shades at level 2, before using level 3.

### 6.2 Home screen (validated by the user)

| | | | |
|---|---|---|---|
| 😂 Laughing | 🤩 Excited | 🥰 Love | 👍 Agree |
| 😲 Shocked | 🤨 Judging | 😬 Awkward | 🤔 Confused |
| 😞 Let down | 😢 Sad | 😠 Angry | 😴 Bored |
| 😨 Scared | 🥺 Sorry | 🙏 Thanks | 🎬 Dialogues |

### 6.3 Draft level-2 shades — **for user review**

Shades marked † also appear under another feeling (polyhierarchy).

| Feeling | Draft shades |
|---|---|
| 😂 **Laughing** | 🤣 Can't stop laughing · 😏 Sarcastic laugh · 🤦 At a silly statement · 🤭 Holding back a laugh · 😅 Laughing at myself · 😬 Nervous laugh † · 😈 Evil laugh · 🙂 Polite laugh |
| 🤩 **Excited** | 🤩 Can't wait · 🤐 Bottled-up excitement · 💃 Happy dance · 🎉 Yes! We did it · 🔥 Hyped / Let's go · 😆 Happy surprise † · 😌 Proud |
| 🥰 **Love** | 🥹 Aww, cute · 🥰 Love you · 🤗 Hug · ☺️ Blushing · 🫶 Proud of you · 😘 Flirty · 🥺 Missing you † |
| 👍 **Agree** | 👍 Okay / Yes · 💯 Totally agree · 🙋 Same here · 💡 Good idea · 🤝 Deal · 👌 You're right · 🙃 Fine, whatever |
| 😲 **Shocked** | 😶 Speechless · 😳 Disbelief † · 😱 Jaw drop · 😲 OMG · 🤨 Wait, what? · 🤯 Plot twist · 😆 Happy surprise † |
| 🤨 **Judging** | 😑 Silent judging · 👀 Side-eye · 🙄 Eye-roll · 🤨 Seriously? · 😐 Not impressed · 🙅 Disapproval · 🧐 Suspicious † · 😏 I knew it · 😳 Disbelief † |
| 😬 **Awkward** | 🙂 Acting normal · 😬 Cringe · 🙈 Embarrassed · 🤦 Oops, my mistake · 😅 Nervous smile · 🏃 Escaping the chat · 😶 Awkward silence · 🙃 Forced smile |
| 🤔 **Confused** | ❓ What? · 🤔 Thinking · 😵‍💫 Totally lost · 🤷 Don't get it · 🧐 Suspicious † · 🙋 Explain please |
| 😞 **Let down** | 😞 Quiet disappointment · 😔 Expected better · 😮‍💨 Sigh · 💔 Betrayed · 😒 Really? You did this? · 🙁 Plans cancelled · 😑 Not surprised |
| 😢 **Sad** | 😭 Crying · 💔 Hurt · 😔 Lonely · 🥲 Fake crying (joking) · 🥺 Missing you † · 😩 Tired of life · 🫂 Sending sympathy |
| 😠 **Angry** | 😤 Irritated · 😩 Fed up † · 😡 Furious · 😒 Grumpy · 🙅 Don't talk to me · 🧘 Trying to stay calm |
| 😴 **Bored** | 😴 Sleepy · 🥱 Boring / mokka joke · 🙄 Not this again · 😑 Done with this · ⏳ Waiting forever · 🛋️ Lazy · 😩 Fed up † |
| 😨 **Scared** | 😰 Nervous · 😱 Scared · 😬 Result tension · 😨 Panic · 🙈 Can't look · 🤞 Fingers crossed · 😳 Uh-oh |
| 🥺 **Sorry** | 🙏 Sorry · 🥺 Please / pleading · 🥹 Puppy eyes · 😅 My bad · 🙇 Forgive me · 😬 Didn't mean it |
| 🙏 **Thanks** | 🙏 Thank you · 🫡 Respect · 🔥 Vera level · 🏆 You're the best · 🥹 Grateful · 🙇 Bow down · 👏 Clapping |

### 6.4 Draft Dialogues tile — **for user review and additions**

Meanings and mappings are drafts; the user will correct them and add favourites.

| Dialogue (Tanglish) | Meaning used for | Maps to |
|---|---|---|
| Enna koduma Saravanan idhu | Disbelief at something absurd | Shocked › Disbelief |
| Vandhutaan ya vandhutaan | "Here he comes again" — an annoying person shows up | Bored › Not this again |
| Kilambitaanga ya kilambitaanga | "Here they go again" — the same old topic starts | Bored › Not this again; Judging › Eye-roll |
| Mudiyala | "I can't take it anymore" | Angry › Fed up |
| Naanum rowdy dhaan | Mock-tough self-claim, laughing at yourself | Laughing › Laughing at myself |
| Ennamma ippadi panreengale ma | Exasperated disbelief at someone's behaviour | Let down › Really? You did this? |
| Ayyo ayyo | Mock pity / exasperation | Laughing › At a silly statement |

### 6.5 Reaction data model (per shade)

```jsonc
{
  "id": "laughing.sarcastic",
  "primaryParent": "laughing",
  "alsoUnder": ["judging"],              // polyhierarchy (optional)
  "labels": { "en": "Sarcastic laugh", "ta-Latn": "Nakkal sirippu" },
  "aliases": {                            // search only, never shown as labels
    "ta-Latn": ["nakkal", "nakal", "kalaai", "nakkal sirippu"],
    "en": ["sarcastic", "mocking laugh", "yeah right"]
  },
  "emoji": [
    { "char": "😏", "meaning": "smug, knowing smirk" },
    { "char": "🙃", "meaning": "sarcastic 'fine, whatever'" },
    { "char": "😼", "meaning": "cheeky grin" }
  ],
  "gifQueries": ["sarcastic laugh", "yeah right laugh", "mocking laugh"],
  "stickerQueries": ["sarcastic laugh", "smirk"],
  "similar": ["laughing.evil", "judging.side_eye", "laughing.silly_statement", "judging.knew_it"],
  "children": []                          // level-3 shades, if any
}
```

Dialogues are entries with `"type": "dialogue"` and a `"mapsTo"` list of shade ids.

### 6.6 Taxonomy quality rules (enforced by automated tests)

- Every id is unique; every reference (`primaryParent`, `alsoUnder`, `similar`, `mapsTo`) resolves.
- Every shade has ≥ 1 emoji with a meaning, ≥ 2 GIF queries, an English label and a Tanglish label.
- No feeling has more than 12 shades; the home screen has exactly 16 entries.
- Every shade has 2–8 `similar` links.
- No single alias maps to more than 6 shades (keeps search suggestions focused).

---

## 7. Tamil–English content strategy

| Layer | Language | Visible? | Purpose |
|---|---|---|---|
| Tile labels | **English** | Yes | The user reads English well; labels confirm recognition. |
| Tanglish labels | Tanglish | Stored, not shown in v1 | Future label option for friends/family (⏭️). |
| Search aliases | Tanglish + English (+ dialogues) | Only via search | The user's own vocabulary bridges to reactions. |
| Provider queries | English | Never shown | What GIPHY understands; curated per shade. |
| Emoji meanings | English | On long-press | Disambiguate similar emoji. |

Principles:

1. **Language is a bridge, not a requirement.** Navigation works by pictures; words are confirmation.
2. **Tanglish spelling is unstable** — each alias has spelling variants, and search uses
   normalisation (lower-case, collapse doubled letters, *th/dh*, *zh/l* variants) plus small-edit fuzzy matching.
3. **Dialogues are vocabulary.** A dialogue is the user's name for a reaction; in v1 it maps to
   equivalent global content.
4. **Curation workflow:** Claude drafts → the user reviews feelings, a sample of shades and all
   dialogues → the user adds favourite dialogues/slang → data file updated → tests verify integrity.
5. **Future languages:** labels and aliases are keyed by locale (`en`, `ta-Latn`, `ta`, `hi`…), so new
   languages are data additions.
6. Tamil-specific provider queries (e.g. comedian names) and a Tamil content source are ⏭️.

---

## 8. Keyboard UX flows

### F1 — Send an emoji for a nuanced reaction (S1)
1. In WhatsApp, Gboard is open. Tap the **globe/keyboard-switch** key → Reaction Finder home.
2. Tap **😂 Laughing** → shade grid slides in.
3. Tap **Sarcastic laugh** → results.
4. Tap **😏** → inserted into the message box; the Reaction Finder stays open.
5. Optionally tap **⌨ Return to typing**, type "sure da", and press WhatsApp's send.

### F2 — Send a GIF or sticker
1–3. As F1.
4. Tap the **GIFs** tab (or **Stickers**) → animated grid loads.
5. Tap a GIF → inserted into WhatsApp (WhatsApp may show its own send/preview step).
6. The Reaction Finder stays on the same results for another pick.

### F3 — Preview before sending
At step 5 of F2, **long-press** → larger animated preview with **Insert** and **Close**.

### F4 — Reuse a recent reaction (S10)
Switch in → tap an item in the **Recent** row → inserted. (1 + 1 taps.)

### F5 — "Close, not quite"
On results, tap **Close, not quite** → a strip of 4–8 similar reactions (e.g. from *Sarcastic laugh*:
Evil laugh, Side-eye, At a silly statement, I knew it) → tap one → its results.

### F6 — Dialogues (S5)
Home → **🎬 Dialogues** → dialogue tiles → tap *Enna koduma Saravanan idhu* → results for Disbelief,
headed with the dialogue.

### F7 — Search with the user's own word (S11)
Home → **🔍** → compact A–Z keyboard → type "nakkal" → suggestions *Laughing › Sarcastic laugh*,
*Judging › Side-eye* → tap → results.

### F8 — App doesn't accept GIFs (e.g. possibly Instagram DMs)
Tap a GIF → banner "This app doesn't accept GIFs from keyboards" with **Share instead** → Android
share sheet → choose the app/chat.

### F9 — Offline
Home, shades, emoji, Recent emoji, search and dialogues work. Stickers/GIFs tabs show
"No internet — emoji still work" with a retry button.

### F10 — No GIPHY key yet
Stickers/GIFs tabs show "Add your free GIPHY key in settings to see GIFs" with a button that opens settings.

### F11 — First-run setup
Install → open app → **Step 1** Enable keyboard (opens system settings) → **Step 2** Explanation of
Android's standard "this keyboard may collect text" warning and why it doesn't apply → **Step 3**
Paste GIPHY key (skippable) → **Step 4** Try-it field to practise switching → Done.

### Navigation rules
- **Back** goes up one level; on home it does nothing (Return to typing is a separate button).
- Breadcrumb segments are tappable shortcuts.
- Switching away and back restores the **home screen** (fresh start each time). 🔶
- The system back gesture closes the keyboard (Android standard); in-keyboard Back is used for navigation.

---

## 9. Wireframe descriptions

Dimensions assume a 360 dp-wide portrait phone. Panel height ≈ standard keyboard + 15–20%.

### W1 — Home
```
┌────────────────────────────────────────────┐
│ ⌨ Typing        Reaction Finder        🔍  │  top bar (44 dp)
│ Recent: 😂 🙄 [gif] 😏 🤦 [stk] 😬  →      │  recent row (48 dp, scrolls)
├──────────┬──────────┬──────────┬───────────┤
│   😂     │   🤩     │   🥰     │   👍      │
│ Laughing │ Excited  │  Love    │  Agree    │
├──────────┼──────────┼──────────┼───────────┤
│   😲     │   🤨     │   😬     │   🤔      │
│ Shocked  │ Judging  │ Awkward  │ Confused  │
├──────────┼──────────┼──────────┼───────────┤
│   😞     │   😢     │   😠     │   😴      │
│ Let down │   Sad    │  Angry   │  Bored    │
├──────────┼──────────┼──────────┼───────────┤
│   😨     │   🥺     │   🙏     │   🎬      │
│ Scared   │  Sorry   │ Thanks   │ Dialogues │
└──────────┴──────────┴──────────┴───────────┘
```
Clean, neutral tiles (uniform surface colour); emoji ~28 sp, label ~12 sp. Light/dark follows the phone.

### W2 — Shades (e.g. Laughing)
```
┌────────────────────────────────────────────┐
│ ←  Laughing                            🔍  │
├──────────┬──────────┬──────────┬───────────┤
│ [still]  │ [still]  │ [still]  │ [still]   │
│Can't stop│Sarcastic │Silly     │Holding    │
│          │  laugh   │statement │back       │
├──────────┼──────────┼──────────┼───────────┤
│ ...      │ ...      │ ...      │ ...       │
└──────────┴──────────┴──────────┴───────────┘
```
Tiles show a cached image still, or the shade's emoji when offline/not yet loaded.

### W3 — Results
```
┌────────────────────────────────────────────┐
│ ←  Laughing › Sarcastic laugh  [Close, not quite] │
│ 😏  🙃  😼  🤭  😆  😹                       │  emoji row (long-press = meaning)
│ [ Stickers ]  [ GIFs ]                      │  tabs
├──────────┬──────────┬──────────┬───────────┤
│ [anim]   │ [anim]   │ [anim]   │ [anim]    │  scrollable grid
│ [anim]   │ [anim]   │ [anim]   │ [anim]    │
│                         Powered by GIPHY    │
└────────────────────────────────────────────┘
```

### W4 — Long-press preview
A centred card over the results: a large animated preview, with **Insert** and **Close** buttons.
Tapping outside closes it.

### W5 — "Close, not quite" strip
A horizontal strip slides down under the top bar with 4–8 similar reaction chips (emoji + label).

### W6 — Search
```
┌────────────────────────────────────────────┐
│ ←  [ nakkal_                      ] ✕      │
│ Laughing › Sarcastic laugh                 │  suggestions
│ Judging › Side-eye                         │
│ 🔎 Search GIFs for "nakkal"                 │
├────────────────────────────────────────────┤
│ q w e r t y u i o p                        │  compact A–Z keys
│  a s d f g h j k l                         │
│   z x c v b n m  ⌫                         │
│ [  space  ]                                │
└────────────────────────────────────────────┘
```

### W7 — Dialogues
Same 4 × 3 grid; each tile shows 🎬 + the dialogue in Tanglish (2 lines max, ellipsis) and the
mapped reaction in small English text.

### W8 — States
- **Loading**: grey shimmering placeholders in the grid; emoji row is immediate.
- **Empty**: "Nothing found here — try Close, not quite" with that button.
- **Offline / no key / rate-limited**: short message + action (Retry / Open settings / "Try again in a few minutes").

### W9 — Settings app screen
Sections: Setup status (keyboard enabled? ✓/✗ with fix button) · GIPHY key (paste, test, remove) ·
Feedback (slide transitions, vibration, press highlight) · Content rating · Clear Recent ·
Xiaomi tips · Share diagnostic log · About & attributions.

---

## 10. Technical architecture

### 10.1 Overview

```
┌──────────────────────── Android app ────────────────────────┐
│  ime/           Keyboard service + panel UI (Compose)        │
│  insert/        Content insertion (commitContent, share)     │
│  giphy/         GIPHY implementation of ContentProvider      │
│  storage/       Settings, API key, Recent (DataStore)        │
│  settings/      Setup & settings activity                    │
└───────────────▲──────────────────────────────────────────────┘
                │ depends on
┌───────────────┴──────────── core (pure Kotlin) ─────────────┐
│  taxonomy/  data model, JSON loader, validator              │
│  navigation/ state machine (home → feeling → shade → results)│
│  search/    Tanglish normaliser + fuzzy alias matcher       │
│  content/   ContentProvider interface, query merging        │
│  recent/    Recent-items logic (storage-agnostic)           │
└─────────────────────────────────────────────────────────────┘
   assets/taxonomy.json  ← all reaction content (data, not code)
```

### 10.2 Key decisions

| Area | Decision | Rationale |
|---|---|---|
| Language | **Kotlin** | Native Android keyboard APIs; the core can later become Kotlin Multiplatform for Windows/iOS. |
| Modules | `:core` (pure Kotlin/JVM, no Android) + `:app` (Android) | Taxonomy, search and provider logic are platform-independent and fast to unit-test. |
| Keyboard | `InputMethodService` | Standard Android keyboard API. |
| UI | Jetpack Compose hosted in the keyboard window | Fast grid/animation work; requires lifecycle wiring in the IME (known pattern). Fallback: Android Views (R-5). |
| Emoji insertion | `InputConnection.commitText` | Universal. |
| GIF/sticker insertion | `InputConnectionCompat.commitContent` + `FileProvider` URI, after checking `EditorInfoCompat.getContentMimeTypes` | The official keyboard image-insertion API; supported MIME types decide GIF vs sticker vs share fallback. |
| Fallback | `Intent.ACTION_SEND` share sheet | For apps that don't accept keyboard content. |
| Networking | OkHttp + kotlinx.serialization | Small, well-tested; HTTP cache for results. |
| Image loading | Coil (with GIF/animated WebP decoding) | Animated grid support; memory and disk caches. |
| Storage | Jetpack DataStore | Settings, key, Recent — no database needed. |
| Taxonomy | JSON asset, loaded once, validated by tests | Data/presentation separation; extensible. |
| Provider | `ContentProvider` interface; `GiphyProvider` in v1 | Swappable (KLIPY etc.) without UI changes. |
| Build | Gradle; GitHub Actions builds a signed APK and attaches it to a GitHub Release | Free; the user downloads from GitHub on the phone. |
| Signing | Dedicated release key stored as GitHub secrets | Updates install over the previous version. |
| Min / target SDK | min 26 (Android 8.0), target latest stable | Wide reach for friends; Android 14+ primary. |

### 10.3 Insertion logic (pseudocode)

```
onTapContent(item):
  types = getContentMimeTypes(currentEditorInfo)
  if item.isSticker and supports(types, "image/webp.wasticker" or "image/webp"):
      commitContent(webpFile, matchingType)
  else if supports(types, "image/gif"):
      commitContent(gifFile, "image/gif")
  else:
      show "Share instead" banner → ACTION_SEND
  recent.add(item)
```
(Exact sticker formats are confirmed in Milestone 0.)

### 10.4 Data flow for results

1. User opens a shade → emoji row from taxonomy (instant, offline).
2. Tab shown → `ContentProvider.search(queries, type)` → merge results from the shade's queries,
   de-duplicate, keep provider order → cache in memory for the session.
3. Grid renders animated previews (small renditions); tap downloads the full rendition to the
   cache directory → insertion.

---

## 11. Cross-platform feasibility

| Capability | Android | Windows | iPhone |
|---|---|---|---|
| Custom keyboard | ✅ Full (InputMethodService) | ❌ No keyboard route into WhatsApp Desktop | ✅ Keyboard extension (text only) |
| Insert emoji | ✅ Direct | 🔶 Copy + paste (auto-paste possible) | ✅ Direct (text) |
| Insert GIF/sticker | ✅ Direct (commitContent) where the app supports it | 🔶 Copy to clipboard → paste into WhatsApp Desktop (animated GIF behaviour to verify) | 🔶 Copy → the user taps Paste; needs "Allow Full Access" |
| Entry point | Globe/keyboard-switch key | Global shortcut opens a floating window | Globe key |
| Distribution cost | Free (sideload; free hobbyist account to share) | Free (unsigned app shows a SmartScreen warning) | ❌ Free Apple ID: Mac required, installs expire every 7 days, 3 devices; otherwise **$99/year** |
| Fits zero-cost rule | ✅ | ✅ | ❌ (unless the user accepts the cost later) |

**Shared across platforms:** `taxonomy.json`, the core module (navigation state, search, provider
interface, query merging). **Platform-specific:** the input surface (keyboard / floating window),
insertion, storage, and UI.

**Recommendation:** Android only for now (confirmed by the user). If Windows comes next, reuse the
core via Kotlin/JVM (Compose Desktop) as a floating companion window. iPhone stays parked until
the user decides on Apple's membership cost.

---

## 12. External API and integration assessment

| Provider | Status (Dec 2026) | Free tier | Terms highlights | Verdict |
|---|---|---|---|---|
| **GIPHY** | Active | Beta key: 100 calls/hour, ≤ 50 results/request; GIF + sticker search | "Powered by GIPHY" attribution; production tier is by application with negotiated pricing; GIPHY says a beta key suffices for most apps | ✅ **v1 provider** |
| **KLIPY** | Active; Tenor-compatible | Test key 100 calls/hour; free unlimited production key on request | Branding required; ad monetisation model — whether ads are mandatory is unverified | 🔶 Backup, only if usable without ads |
| **Tenor** | **Public API shut down 30 June 2026** | — | Only inside Google products | ❌ Not available |

Usage estimate: a few sessions/day × ≤ 2 calls per results screen × a few screens per session
≈ 10–40 calls/day — far below 100/hour, even for a small friends group.

**Integration rules:** HTTPS only; queries come only from taxonomy data or the user's explicit
search text; no user identifier is sent; respect rate-limit responses with backoff and a clear
message; attribution always visible on provider content.

**Platform integrations:**

| App | GIF via keyboard | Sticker via keyboard | Status |
|---|---|---|---|
| WhatsApp | ✅ Known to work (Gboard) | ✅ Reported (`image/webp.wasticker`); animated may arrive static | Verify in Milestone 0 |
| Instagram DMs | ❓ Unconfirmed | ❓ Unconfirmed | Verify in Milestone 0; share-sheet fallback |
| WhatsApp long-press reactions | ❌ Uses WhatsApp's own picker | — | Out of scope |

---

## 13. Privacy and security

| Topic | Requirement |
|---|---|
| Conversation content | The keyboard **never reads** chat text: no `getTextBeforeCursor`/`getExtractedText` calls, no clipboard reading. It only *writes* emoji and content. |
| Typed text | The only text typed into the Reaction Finder is its own search box; search text is used locally, and sent to GIPHY **only** when the user taps "Search GIFs for …". |
| What leaves the phone | Provider search queries (curated English phrases or the user's explicit GIF search) and image downloads. **Nothing else** — no analytics, no crash reports, no identifiers. |
| On-device data | Settings, GIPHY key, Recent items, media cache — app-private storage only. |
| Backups | App data excluded from cloud backup (key and Recent stay on the device). |
| GIPHY key | Pasted by the user; stored in app-private storage (optionally encrypted with Android Keystore); never logged; masked in the UI; removable. |
| Android keyboard warning | Android shows a standard warning when enabling any third-party keyboard. Onboarding explains it and what this keyboard does and does not do. |
| Permissions | `INTERNET` only. No contacts, storage, microphone or location. |
| Logs | The local diagnostic log never contains search text, keys or app content; it is shared only manually by the user. |
| Copyright | v1 uses provider-licensed content only; no bundled film stills or clips. |

---

## 14. MVP feature list

**In v1 (Android):**

1. Reaction-only keyboard with switch-in, Return to typing, Back and breadcrumb.
2. Home: Recent row + 4 × 4 feelings grid (16 feelings incl. Dialogues).
3. Shades: 4 × 3 grid per feeling; optional level 3; polyhierarchy.
4. Results: emoji row (tap inserts and stays; long-press meaning) + Stickers/GIFs tabs (animated; tap inserts; long-press preview).
5. "Close, not quite" similar reactions.
6. Dialogues tile mapping dialogues to reactions.
7. Search box with compact A–Z keys, Tanglish/English/dialogue aliases, fuzzy matching.
8. GIPHY integration with a user-pasted key, attribution, caching, offline/error states.
9. Share-sheet fallback for apps that don't accept keyboard content.
10. Settings: key, feedback toggles (slide, vibration, press highlight), content rating, clear Recent, Xiaomi tips.
11. Light/dark following the phone; clean neutral style.
12. Taxonomy data file (reviewed by the user) with automated integrity tests.
13. GitHub Actions build → signed APK on GitHub Releases.

**After v1 (⏭️):** past picks first · favourites · trending tab · user-added words · Occasions tile ·
Tanglish labels option · Tamil content source / Tamil queries · KLIPY provider · AI exploration ·
Windows companion · iPhone (cost decision) · friends & family distribution (hobbyist account).

---

## 15. Development roadmap

Each milestone ends with a build the user installs from GitHub and a short check-in.

| Milestone | Goal | Deliverables | Exit criteria |
|---|---|---|---|
| **M0 — Phone test** | Prove the risky platform behaviour on the user's Xiaomi before building the product. | Minimal test keyboard that: shows the focused app's accepted content types; inserts a bundled GIF, a static WebP sticker, an animated WebP sticker and an emoji; tries the share fallback. GitHub Actions build + signing + Release download. | The user reports results for WhatsApp and Instagram; install path from GitHub works on HyperOS. |
| **M1 — Taxonomy & core** | Content and engine, no UI. | `taxonomy.json` (all 16 feelings, shades, dialogues, emoji meanings, queries, similar links); core module (loader, validator, navigation state, search); unit tests. | The user approves the taxonomy draft; all integrity tests pass. |
| **M2 — Offline keyboard** | The full navigation experience with emoji. | Home/shades/results UI, emoji insert + meanings, Recent, Back/breadcrumb, Close-not-quite, Dialogues, theme, feedback toggles, settings screen, onboarding. | The user can send every example reaction (S1–S9) as emoji within the tap budget, offline. |
| **M3 — GIFs & stickers** | Online content. | GIPHY provider, key paste/validation, Stickers/GIFs tabs, animation, long-press preview, insertion + share fallback, caching, offline/no-key/rate-limit states, attribution, shade tile stills. | GIFs/stickers insert into WhatsApp from all example reactions; fallback works where unsupported. |
| **M4 — Search** | The user's-own-words shortcut. | Compact A–Z keys, Tanglish normaliser, fuzzy matching, suggestions, "Search GIFs for …". | Aliases and dialogues find the right reaction, including spelling variants. |
| **M5 — Polish & v1** | Daily-use quality. | Performance tuning, accessibility pass, Xiaomi-specific fixes, taxonomy tuning from real use, docs of platform limitations. | Acceptance criteria (section 17) pass; v1 Release published. |

Order rationale: the highest-uncertainty platform question is answered first (M0), then the content
that drives everything (M1), then value that works offline (M2), then online content (M3).

---

## 16. Testing strategy

| Level | What | How |
|---|---|---|
| Taxonomy integrity | Section 6.6 rules on `taxonomy.json` | JVM unit tests in `:core`, run on every push |
| Core logic | Navigation state machine, polyhierarchy, similar links, query merging, Recent | JVM unit tests |
| Search | Tanglish normalisation and fuzzy matching | Table-driven tests: input → expected top suggestion (e.g. "nakal" → Sarcastic laugh) |
| Provider | GIPHY parsing, errors, rate limits, offline | Tests against recorded JSON fixtures with a mock HTTP server; no real key in CI |
| Insertion logic | MIME-type decision (GIF / sticker / share) | Unit tests with fake `EditorInfo` content types |
| UI | Grid rendering, navigation, breadcrumb, Close-not-quite, states | Compose UI tests (Robolectric where possible) |
| Device (manual) | WhatsApp & Instagram insertion, HyperOS install, keyboard switching, light/dark, vibration | Checklist run on the user's Xiaomi at the end of M0, M2, M3, M5 |
| Performance | Panel open time, transition time, first results time | Measured on the device against NFR-1–3 |
| Accessibility | TalkBack labels, touch targets, contrast | Automated checks + manual TalkBack pass |
| Privacy | No chat-reading APIs, no extra permissions, no unexpected network calls | Code check for banned API calls; manifest permission check; network calls observed during a device test |
| CI | Build + all JVM/Robolectric tests | GitHub Actions on every push; Release build on tags |

---

## 17. Acceptance criteria

v1 is accepted when, on the user's Xiaomi (Android 14+):

| ID | Criterion |
|---|---|
| AC-1 | The app installs from a GitHub Release download and the keyboard can be enabled via onboarding. |
| AC-2 | From WhatsApp with Gboard open, one tap on the keyboard-switch key shows the Reaction Finder home within ~300 ms. |
| AC-3 | Each scenario S1–S9 reaches its target reaction in ≤ 3 taps from home (≤ 4 if level 3). |
| AC-4 | Tapping an emoji inserts it and keeps the Reaction Finder open; long-press shows its meaning. |
| AC-5 | Tapping a GIF inserts it into a WhatsApp chat as an animated GIF; tapping a sticker inserts it into WhatsApp (format per M0 findings). |
| AC-6 | In an app that does not accept keyboard content, tapping a GIF offers Share, and sharing works. |
| AC-7 | Long-pressing a GIF/sticker shows a larger preview with Insert. |
| AC-8 | "Close, not quite" shows 4–8 similar reactions for every shade. |
| AC-9 | Every dialogue in the Dialogues tile opens results for its mapped reaction. |
| AC-10 | Searching "nakkal", "nakal" or "enna koduma" suggests the intended reaction first. |
| AC-11 | With the phone offline: home, shades, emoji, search and dialogues work; GIF tabs show the offline message. |
| AC-12 | Without a GIPHY key: emoji work; GIF tabs explain how to add a key. |
| AC-13 | Recent row shows sent items; tapping one re-inserts it; Clear Recent empties it. |
| AC-14 | Theme follows the phone's light/dark mode; each feedback toggle works. |
| AC-15 | The app requests only the `INTERNET` permission, and nothing but provider requests leaves the phone. |
| AC-16 | All automated tests pass in CI. |

---

## 18. Technical risks and mitigations

| ID | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| R-1 | Instagram DMs don't accept keyboard GIFs/stickers. | Medium | Medium | Test in M0; share-sheet fallback (FR-26). |
| R-2 | WhatsApp shows animated stickers as static, or rejects GIPHY sticker formats. | Medium | Low–Medium | Test in M0; send animated items as GIFs; convert stickers to the format WhatsApp accepts. |
| R-3 | GIPHY results for nuanced shades are poor ("holding back a laugh"). | High | High | Several curated queries per shade; tune queries during M3/M5 from real results; emoji row always available. |
| R-4 | Taxonomy doesn't match the user's mental model. | Medium | High | User review in M1; tune after real use in M5; "Close, not quite" and search as safety nets. |
| R-5 | Compose inside a keyboard window has lifecycle/performance issues. | Low–Medium | Medium | Known setup pattern; spike in M0/M2; fallback to Android Views. |
| R-6 | HyperOS restrictions (installs, keyboard behaviour, background limits). | Medium | Medium | Test install and keyboard in M0; Xiaomi tips screen. |
| R-7 | GIPHY changes beta-key limits or terms. | Low–Medium | High | Provider interface; KLIPY as backup; caching; minimal call budget. |
| R-8 | GIPHY terms restrict caching shade-tile stills. | Medium | Low | Check terms in M3; fall back to emoji tiles at level 2. |
| R-9 | Thin Tamil content disappoints. | High | Medium | Accepted for v1; Dialogues bridge to global content; Tamil source ⏭️. |
| R-10 | Android developer verification blocks sharing with friends. | Low (personal) | Medium (sharing) | Personal install unaffected; free hobbyist account for sharing. |
| R-11 | Mature content appears in results. | Medium | Medium | Default PG-13 rating; setting to change. |
| R-12 | Losing the signing key prevents updates. | Low | Medium | Key stored as GitHub secrets plus a backup the user keeps. |
| R-13 | Scope creep (learning, occasions, iOS). | Medium | Medium | Strict v1 list (section 14); ⏭️ items tracked separately. |

---

## 19. Open items and assumptions register

| ID | Type | Item | Resolve in |
|---|---|---|---|
| A-1 | 🔶 | Recent row shows sent items (emoji/stickers/GIFs) and tap re-inserts directly. | PRD review |
| A-2 | 🔶 | Switching away and back resets to home. | PRD review |
| A-3 | 🔶 | Default content rating PG-13 (user can change). | PRD review |
| A-4 | 🔶 | Shade tiles use cached GIPHY stills, with emoji as fallback. | M3 (terms check) |
| A-5 | 🔶 | Draft shades (6.3) and dialogues (6.4) are correct and sufficient. | M1 user review |
| O-1 | ❓ | WhatsApp sticker format and animated sticker behaviour. | M0 |
| O-2 | ❓ | Instagram DM support. | M0 |
| O-3 | ❓ | Whether WhatsApp's reaction picker has a search box on the user's version (possible future workaround). | M0 (manual check) |
| O-4 | ❓ | KLIPY without ads. | ⏭️ |
