# Visual Reaction Finder — Discovery Notes

Living requirements summary maintained during product discovery.
Status: **Discovery complete** (Categories A–M). Consolidated requirements: [`docs/PRD.md`](PRD.md) — awaiting user approval; no implementation before approval.

Legend: ✅ Confirmed · 🔶 Assumption (to validate) · ⚠️ Risk / platform limit · ❓ Open question · ⏭️ Deferred (after v1)

---

## 1. Problem statement (refined after Phase 1)

The user knows the reaction they want and recognises it instantly when they see it, but
today's emoji, sticker and GIF tools are **recall-based**: they require typing a keyword
before showing anything.

The core issue is a **vocabulary mismatch**, not an absence of words:

- The user's own vocabulary for reactions is Tamil words (e.g. *nakkal*, *kalaai*), Tamil
  film dialogues (e.g. *"Enna koduma Saravanan idhu"*), or precise English words.
- Content providers index content with broad English tags (*laugh*, *lol*, *shock*).
- Result: the user settles for a close-enough reaction, scrolls what they already have, or
  gives up and types text instead.

The user can comfortably **read** English (tile labels are English); the difficulty is
**recalling** the right English phrase. Recognition beats recall for words as well as faces.

**Product role:** a translator between how the user thinks about a reaction and how content
is indexed. Visual browsing is the primary bridge; the user's own words (Tanglish, film
dialogues) typed into an optional search box are a secondary bridge.

---

## 2. Findings by phase

### Phase 1 — Category A: Problem understanding

| | Finding |
|---|---|
| ✅ | Difficult situations: friends-group banter, one-on-one casual chats, family groups. Work chats are not a priority. |
| ✅ | Current workarounds: settle for a close-enough reaction, scroll existing emoji/stickers, or type text / skip. |
| ✅ | Emoji, stickers and GIFs are **equally** frustrating → one shared navigation model serves all three. |
| ✅ | The user usually *has* a word: a Tamil word, a film dialogue, or an English word that search misinterprets. |
| ✅ | Recognition cues: facial expression, gesture/body language, caption text, specific character/scene. |
| ✅ | Desired content: Tamil cinema/meme content and generic content, roughly equally. |
| ✅ | Sending modes: reaction alone, reaction + text, WhatsApp long-press message reaction. |
| ✅ | Speed target: under ~5 seconds, about 3 taps. |

### Phase 2 — Category B: Target users and usage

| | Finding |
|---|---|
| ✅ | Audience: personal use first; possibly shared with friends & family later. |
| ✅ | **Zero cost**: free for users (no ads, no subscriptions), no running costs (no paid APIs/servers/AI), no one-time fees (no Play Store registration). |
| ✅ | Target apps: WhatsApp and Instagram DMs. |
| ✅ | Usage frequency: a few times a day. |
| ✅ | Keyboard model: a **reaction-only keyboard** the user switches to; their existing keyboard (e.g. Gboard) stays for normal typing. |
| ✅ | The user writes Tamil in **Tanglish** (Latin letters), e.g. *"enna da idhu"*. |
| ✅ | Optional word search wanted as a shortcut (Tanglish words, film dialogues, English); visual browsing stays primary. |
| ✅ | No tone/safety filtering — the user judges what suits each chat. |

### Phase 3 — Category C: Emotion taxonomy and navigation

| | Finding |
|---|---|
| ✅ | **Feeling-first mental model.** In two card-sort tests the user picked the feeling tile first (Laughing for a sarcastic laugh; Awkward for "pretending all is normal"). The intent-first hypothesis is rejected. |
| ✅ | Social nuance (sarcastic, holding back, pretending…) lives at **level 2** as shades of a feeling. |
| ✅ | Depth: **feeling → shade → results**; a level 3 appears only where a shade is too broad. Tap budget: 1 (switch in) + 3. |
| ✅ | When nothing fits: a **"Close, not quite"** button shows neighbouring/similar reactions. In-keyboard Back navigation also exists. |
| ✅ | Tile visuals: **emoji for level-1 feelings; real sticker/GIF stills for level-2 shades**. |
| ✅ | Results layout: **emoji row on top + Stickers / GIFs tabs** below. |
| ✅ | Tamil film-dialogue reactions appear **both** inside the matching feeling **and** in a dedicated Dialogues tile. |
| ✅ | The taxonomy is a **polyhierarchy** — one reaction can live under several parents. Mixed emotions use the same rule (listed under each feeling). |

### Phase 4 — Category D: Language and culture

| | Finding |
|---|---|
| ✅ | **Tile labels in English.** Tanglish labels are still stored in the data (future label option for friends/family). |
| ✅ | Tanglish words and film dialogues work as **search aliases** in the optional search box. |
| ✅ | The user's own slang/words attached to reactions. ⏭️ |
| ✅ | Occasions (good morning, birthdays, Pongal/Deepavali, condolences). ⏭️ |
| ✅ | Content curation: Claude drafts the taxonomy (feelings, shades, dialogues, hidden English keywords); the user reviews feelings + a sample of shades and adds favourite dialogues/slang. |
| 🔶 | Data model supports additional languages later (labels and aliases per locale). |

### Phase 5 — First-screen validation and Category E: Emoji

| | Finding |
|---|---|
| ✅ | **First screen: 16 feelings in a 4 × 4 grid** (deeper levels stay 4 × 3). See section 3. |
| ✅ | Emoji grouped by feeling/shade; several emoji per reaction (emoji row on results). |
| ✅ | **Long-press an emoji shows its meaning** (e.g. 🙃 = sarcastic "fine, whatever"). |
| ✅ | **Tap inserts the emoji and keeps the Reaction Finder open** (to add 😂😂😂 or switch back and type). A button returns to the typing keyboard. |

### Phase 6 — Category F: Stickers

| | Finding |
|---|---|
| ✅ | **No import of the user's own sticker collection.** Stickers come from free online sources only. |
| ✅ | Today's sticker sources: saved from friends' chats, Gboard stickers. Collection size: under 50. |

### Phase 7 — Category G: GIFs (and online stickers)

| | Finding |
|---|---|
| ✅ | **Global content is acceptable for v1** even if Tamil cinema/meme coverage is thin. |
| ✅ | GIFs and animated stickers **always animate** in the results grid. |
| ✅ | **Tap inserts; long-press shows a bigger preview** (same pattern as emoji). |
| ✅ | Learning features — past picks first, pinned favourites, trending tab. ⏭️ |
| 🔶 | A simple **Recent row** on the first screen *is* in v1 (needed for the speed target; stored on-device only). |

### Phase 8 — Category H: Keyboard experience

| | Finding |
|---|---|
| ✅ | Reaction Finder is **about 15–20% taller** than the typing keyboard so all 16 first-screen tiles fit without scrolling. |
| ✅ | After sending a GIF/sticker the keyboard **stays on the same results** (emoji behave the same). |
| ✅ | **Two-handed, portrait** use. No special one-handed mode or landscape layout in v1. |
| 🔶 | Top bar: Back, breadcrumb (e.g. *Laughing › Sarcastic laugh*), Search, Return-to-typing-keyboard. |

### Phase 9 — Category I: Platforms

| | Finding |
|---|---|
| ✅ | Test phone: **Xiaomi / Redmi / POCO (HyperOS), Android 14+**. |
| ✅ | Install path: **download the APK from GitHub** (built free by GitHub Actions). |
| ✅ | **Android only for now**; Windows and iPhone undecided. iPhone conflicts with zero cost (Mac + 7-day installs, or $99/year). |

### Phase 10 — Categories J & K: Visual design and intelligence

| | Finding |
|---|---|
| ✅ | Style: **clean & neutral** (uniform tiles). |
| ✅ | Theme: **follows the phone's light/dark setting**. |
| ✅ | Feedback: **quick slide between levels, light vibration on tap, tile press highlight** — each toggleable in settings. |
| ✅ | **No AI in v1**; keep the design open to explore AI later. |

### Phase 11 — Categories L & M: Privacy, data and scope

| | Finding |
|---|---|
| ✅ | **Nothing leaves the phone** except GIF/sticker search words to GIPHY. No crash reports or analytics; a local log the user may share manually. |
| ✅ | GIPHY key: the user **pastes it into the app** on first run. |
| ✅ | **Dialogues tile stays in v1** as a shortcut to equivalent global reactions. |
| ✅ | First milestone: **phone test** (WhatsApp/Instagram insertion on the Xiaomi) before building the full v1. |

---

## 3. Draft first screen (validated by the user)

```
Recent: (last used reactions)
+----------+----------+----------+----------+
| 😂 Laughing | 🤩 Excited | 🥰 Love    | 👍 Agree   |
| 😲 Shocked  | 🤨 Judging | 😬 Awkward | 🤔 Confused|
| 😞 Let down | 😢 Sad     | 😠 Angry   | 😴 Bored   |
| 😨 Scared   | 🥺 Sorry   | 🙏 Thanks  | 🎬 Dialogues|
+----------+----------+----------+----------+
```

Mapping of the user's original examples:

| Example | Path |
|---|---|
| Laughing at someone's ridiculous statement | Laughing → At a silly statement |
| Laughing sarcastically | Laughing → Sarcastic laugh |
| Trying hard not to laugh | Laughing → Holding back a laugh |
| Shocked and speechless | Shocked → Speechless |
| Looking at someone with disbelief | Shocked → Disbelief (also Judging) |
| Awkward but pretending everything is normal | Awkward → Acting normal |
| Silently judging someone | Judging → Silent judging |
| Excited but unable to express it | Excited → Bottled-up excitement |
| Disappointment without saying anything | Let down → Quiet disappointment |

Shades (level 2) are still to be drafted and reviewed.

---

## 4. Research findings (December 2026)

| Topic | Finding | Impact |
|---|---|---|
| Tenor API | Public API **shut down 30 June 2026**; available only inside Google's own products (Gboard etc.). | Tenor is not an option. |
| GIPHY API | Free **beta key**: 100 calls/hour, max 50 results/request; GIF + sticker search; "Powered by GIPHY" attribution required. Production tier = application + negotiated pricing. GIPHY states a beta key is sufficient for most apps. | ✅ Primary provider for v1 within the zero-cost rule. |
| KLIPY API | Tenor-compatible replacement: GIFs, stickers, memes, clips. Test key 100 calls/hour; free unlimited production key on request; branding required; business model includes ads in results (whether mandatory is unverified). | 🔶 Backup provider, only if usable without ads. |
| WhatsApp + keyboard content | WhatsApp accepts GIFs from keyboards (Gboard does this); a keyboard developer reports WhatsApp's chat field accepts stickers via commitContent (`image/webp.wasticker`). One unverified report: animated WebP stickers may arrive static. | ✅ Feasible — confirm on a real device. |
| Instagram DMs | No confirmation found that the DM composer accepts keyboard-inserted GIFs/stickers. | ⚠️ Test early; fallback = Android share sheet. |
| WhatsApp long-press reactions | "+" opens WhatsApp's own full emoji list; a search field appears only in beta reports. | ❌ Not supported in v1; revisit after device testing. |
| Android developer verification | From 2026–2027, apps on certified devices must come from verified developers. Free student/hobbyist account allows limited distribution (20 devices; reportedly raised to 50 in Nov 2026) without fees. "Advanced flow" lets power users install unverified apps. No India enforcement date announced. | Personal use OK; sharing with friends needs the free hobbyist account. |

Sources: Tenor shutdown — news.ycombinator.com/item?id=46603473, gigazine.net (2026-07-01), en.wikipedia.org/wiki/Tenor_(website);
GIPHY — developers.giphy.com/faq, support.giphy.com (API fees article), developers.giphy.com/docs/api;
KLIPY — klipy.com/developers, docs.klipy.com, zuplo.com/learning-center/klipy-api;
WhatsApp stickers — github.com/WhatsApp/stickers/issues/1167, technetexperts.com (WebP flattening);
Reactions — androidauthority.com (any-emoji reactions), wabetainfo.com (custom reactions);
Developer verification — android-developers.googleblog.com/2026/03/android-developer-verification.html.

---

## 5. Risks and platform limits

| | Risk | Mitigation / next step |
|---|---|---|
| ⚠️ | Keyboard cannot read WhatsApp's saved stickers. | Resolved by scope: no import; online sources only. |
| ⚠️ | Keyboard cannot set WhatsApp long-press reactions. | Out of scope for v1; revisit after device test. |
| ⚠️ | Tamil cinema/meme coverage on GIPHY/KLIPY is unknown and probably thin. | Accepted for v1 (global content OK). Copyright of Tamil film content also avoided this way. |
| ⚠️ | GIPHY beta-key limits (100/hour, 50 results) and terms could change. | Provider behind a swappable interface; KLIPY as backup; cache results. |
| ⚠️ | Instagram DMs may reject keyboard content. | Early device spike; share-sheet fallback. |
| ⚠️ | Animated stickers may arrive static in WhatsApp. | Device spike; prefer GIF for animated content if confirmed. |
| ⚠️ | API key ships inside the app (cannot be fully hidden on a sideloaded app). | Acceptable for personal use with a free key; revisit before sharing (Category L). |
| ⚠️ | Android developer verification for sharing with friends. | Free hobbyist account; personal install unaffected. |
| ⚠️ | In-keyboard search box needs its own mini A–Z keyboard. | Latin letters only (Tanglish/English) keeps it simple. |
| ⚠️ | Switching into the Reaction Finder costs 1 tap (globe/keyboard-switch key). | Counted in the tap budget; switching back is programmatic. |

---

## 6. Open questions

All discovery categories are answered. Remaining assumptions and device-dependent questions are
tracked in the PRD's register (`docs/PRD.md`, section 19).

---

## 7. Decisions log

| Date | Decision |
|---|---|
| 2026-12-16 | Reaction-only keyboard; user keeps existing keyboard for typing. |
| 2026-12-16 | Zero-cost constraint: no paid services, no ads, no store fees. |
| 2026-12-16 | Tamil typed in Tanglish; no tone/safety filter. |
| 2026-12-16 | Feeling-first taxonomy (polyhierarchy); feeling → shade → results (optional level 3). |
| 2026-12-16 | First screen 4×4 (16 feelings); deeper levels 4×3; emoji tiles at level 1, real image tiles at level 2. |
| 2026-12-16 | Results = emoji row + Stickers/GIFs tabs; "Close, not quite" alternatives; dialogues in both feeling and Dialogues tile. |
| 2026-12-16 | English tile labels; Tanglish/dialogue search aliases; own words and occasions deferred. |
| 2026-12-16 | Emoji: tap inserts and stays open; long-press shows meaning. |
| 2026-12-16 | Stickers from online sources only (no import). Tenor unavailable → GIPHY primary, KLIPY backup. |
| 2026-12-16 | GIFs always animate; tap inserts, long-press previews; global content OK for v1; learning features deferred; Recent row in v1. |
| 2026-12-16 | Keyboard ~15–20% taller than Gboard; stays open after sending; portrait, two-handed. |
| 2026-12-16 | Android only (Xiaomi HyperOS, Android 14+); APK via GitHub; Windows/iPhone undecided. |
| 2026-12-16 | Clean neutral style; system light/dark; toggleable slide/vibration/press feedback; no AI in v1. |
| 2026-12-16 | Only GIPHY search words leave the phone; key pasted in app; Dialogues kept as shortcut; start with a phone test. |
