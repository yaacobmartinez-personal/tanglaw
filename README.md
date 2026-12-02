# Tanglaw

Conversation cards in Taglish where every answer is rooted in God's word.

*"Your word is a lamp to my feet and a light to my path."* (Psalm 119:105). In Filipino, *tanglaw* is the light that guides the way.

**Play it:** https://yaacobmartinez-personal.github.io/tanglaw/

## How to play

1. **Itanong.** Draw a card and read the question out loud.
2. **Pakinggan.** Let the person answer. No advice, no interrupting.
3. **Ibalik.** Flip the card and read the back to the person who answered.
4. **Ipagdasal.** Optional: pray for them in one sentence.

## The deck

36 question cards in six suits, plus 4 Dasal wildcards, a cover and a how-to-play card (42 cards).

| Suit | Theme | Picture |
|---|---|---|
| Pahinga | Rest | Night sky and still water (Psalm 23:2) |
| Kapit | Fear and worry | Anchor in a storm (Hebrews 6:19) |
| Halaga | Worth and identity | Pearl of great value (Matthew 13:46) |
| Salamat | Gratitude and joy | Golden harvest (Psalm 65:11) |
| Pag-asa | Hope and waiting | Sunrise (Lamentations 3:23) |
| Kapwa | Others and love | Bayanihan (Galatians 6:2) |

## What's in this repo

| Folder | Contents |
|---|---|
| `app/` | The web app. `index.html` is a single self-contained page: each session shuffles the deck once and never repeats a card until the deck runs out. `tanglaw-app.html` is the same app as published on claude.ai. |
| `content/` | `deck.md`, the full text of every card. |
| `design/project/` | Source files for the card design canvas: 12 style directions, four full-deck proposals, the A4 print sheets (2.5 × 3.5 in cards with bleed and crop marks) and the tuck box template. These are `.dc.html` files for the Design canvas; they need its runtime and don't open on their own. |

The app has no build step. To run it locally, open `app/index.html` in a browser.

## Scripture

Verse quotations are from the ESV® Bible (The Holy Bible, English Standard Version®), copyright © 2001 by Crossway, a publishing ministry of Good News Publishers. Used by permission. All rights reserved.
