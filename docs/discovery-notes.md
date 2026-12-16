# Visual Reaction Finder — Discovery Notes

Living requirements summary maintained during product discovery.
Status: **Discovery in progress** — no implementation until the consolidated PRD is approved.

Legend: ✅ Confirmed · 🔶 Assumption (to validate) · ⚠️ Risk / platform limit · ❓ Open question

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

**Product role:** a translator between how the user thinks about a reaction and how content
is indexed. Visual browsing is the primary bridge; the user's own words (Tanglish, film
dialogues) are a secondary, optional bridge.

---

## 2. Findings by phase

### Phase 1 — Category A: Problem understanding

| | Finding |
|---|---|
| ✅ | Difficult situations: friends-group banter, one-on-one casual chats, family groups. Work chats are not a priority. |
| ✅ | Current workarounds: settle for a close-enough reaction, scroll existing emoji/stickers, or type text / skip. |
| ✅ | Emoji, stickers and GIFs are **equally** frustrating → the problem is in discovery, so one shared navigation model should serve all three. |
| ✅ | The user usually *has* a word: a Tamil word, a film dialogue, or an English word that search misinterprets. |
| ✅ | Recognition cues: facial expression, gesture/body language, caption text, specific character/scene. |
| ✅ | Desired content: Tamil cinema/meme content and generic content, roughly equally. |
| ✅ | Sending modes: reaction alone, reaction + text, WhatsApp long-press message reaction. |
| ✅ | Speed target: under ~5 seconds, about 3 taps. |

### Phase 2 — Category B: Target users and usage

| | Finding |
|---|---|
| ✅ | Audience: personal use first; possibly shared with friends & family later. |
| ✅ | **Zero cost**: free for users, no running costs (no paid APIs/servers/AI), no one-time fees (no Play Store registration). |
| ✅ | Target apps: WhatsApp and Instagram DMs. |
| ✅ | Usage frequency: a few times a day. |
| ✅ | Keyboard model: a **reaction-only keyboard** the user switches to; their existing keyboard (e.g. Gboard) stays for normal typing. |
| ✅ | Tamil is written in **Tanglish** (Latin letters), e.g. *"enna da idhu"*. |
| ✅ | Optional word search wanted as a shortcut (Tanglish words, film dialogues, English); visual browsing stays primary. |
| ✅ | No tone/safety filtering needed — the user judges what suits each chat. |

---

## 3. Working assumptions

| | Assumption |
|---|---|
| 🔶 | Recents/favourites on the first screen → 1-tap reuse; new reactions in 3 taps; rare ones in 4. |
| 🔶 | Taxonomy needs an "intent / social move" dimension (tease, disbelieve, judge…), not only basic emotions. |
| 🔶 | Tanglish spelling varies (nakkal / nakal / nakkall), so search needs fuzzy matching and multiple spellings per term. |
| 🔶 | Because Tamil is typed in Tanglish, the in-keyboard search box only needs a simple Latin-letter layout (no Tamil-script input). |

---

## 4. Risks and platform limits identified so far

| | Risk | Notes |
|---|---|---|
| ⚠️ | A third-party keyboard cannot read WhatsApp's saved stickers. | WhatsApp stores them privately. To confirm in Category F. |
| ⚠️ | The keyboard cannot directly choose a WhatsApp long-press message reaction. | WhatsApp uses its own emoji picker. Possible workaround to test on a device: if that picker has a search box, the keyboard could type a keyword into it. |
| ⚠️ | Copyright on Tamil film content. | Lower risk for private personal use; a serious problem for any public distribution. |
| ⚠️ | Zero-running-cost constraint vs. GIF providers. | Free tiers, rate limits, attribution and terms of Tenor/GIPHY etc. must be verified in Category G. |
| ⚠️ | Android developer verification (sideloading). | From 2026–2027 Google requires apps installed on certified Android devices to come from verified developers. A free student/hobbyist account allows limited distribution (20 devices, reportedly raised to 50 in Nov 2026) without the Play Store fee; power users can still install unverified apps via an "advanced flow". India has no announced enforcement date yet. Sharing with friends will likely need the free hobbyist account. |
| ⚠️ | An in-keyboard search box needs its own mini keyboard. | An Android keyboard cannot use another keyboard to type into its own search field. |
| ⚠️ | Instagram DM support for keyboard-inserted GIFs/stickers is unverified. | To confirm in Category I. |
| ⚠️ | The switch into the Reaction Finder costs one tap (keyboard-switch/globe key). | Counts against the 3-tap budget. Switching back can be programmatic. |

---

## 5. Open questions (next phases)

- ❓ Category C: first-screen organisation (feeling vs intent vs situation), grid size, tile visuals, depth, "none of these" behaviour, mixed emotions.
- ❓ Category D: Tanglish label style, film-dialogue aliases, other languages later.
- ❓ Categories E–G: emoji grouping, sticker sources (own collection import?), GIF provider choice under zero cost.
- ❓ Categories H–M: keyboard layout, cross-platform, design, intelligence, privacy/offline, MVP scope.

---

## 6. Decisions log

| Date | Decision |
|---|---|
| 2026-12-16 | Reaction-only keyboard; user keeps existing keyboard for typing. |
| 2026-12-16 | Zero-cost constraint: no paid services, no store fees. |
| 2026-12-16 | Tamil labels and search in Tanglish. |
| 2026-12-16 | No tone/safety filter in scope. |
