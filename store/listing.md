# Chrome Web Store listing: copy-paste fields

Each heading below matches a field in the Developer Dashboard.

---

## Package
Upload `store/tube-focus-mode-0.2.0.zip` (rebuild first with `npm run build`, then zip the *contents* of `dist/`).

---

## Store listing tab

### Description
```
YouTube, minus the rabbit hole.

You open YouTube for one tutorial. Forty minutes later you're watching a stranger restore a rusty knife. Tube Focus Mode filters YouTube down to what you're actually there for, without taking YouTube away.

WHAT IT DOES
• Filters the homepage video by video. Cards that match your focus stay sharp; the rest blur in place.
• Gates every video you open. Off-topic videos show a "not today" screen and won't play.
• Blocks Shorts while focus mode is on, and hides recommendations and end screens.
• Locked work hours: set weekly windows (say Mon–Fri, 9:00–18:00) when focus mode turns on by itself and can't be switched off.

HOW IT DECIDES
1. Pinned videos and playlists are always allowed.
2. Allowed channels (by @handle) are always allowed.
3. Everything else can be checked by Jev, TypeSafe's classification model: "Does this video match the topics this person wants to focus on?" You describe your topics in plain words, like "Notion tutorials, focus music, programming", and set how strict it should be with a slider.

Steps 1 and 2 never leave your browser. Step 3 is optional and off until you allow it.

WHAT YOU NEED
Topic checks use your own TypeSafe API key (https://typesafe.ai), billed to your TypeSafe account: roughly $0.003–$0.008 per 1,000 videos checked. A built-in cap of 1,000 checks per day keeps a bad day from costing more. Without a key, Shorts blocking, pinned videos, allowed channels and locked hours all still work.

PRIVACY
No account, no analytics, no tracking, no server of ours. Your settings stay in your browser, your API key stays on this device. When topic checks are on, only a video's title, channel name and description (plus your topic text) are sent to TypeSafe.

Open source: https://github.com/OriolSegarra/tube-focus-mode
Built by Síntesi Studio.
```

### Category
Productivity → Workflow & Planning (or "Productivity" if that's the only level offered)

### Language
English

### Graphic assets
| Field | File |
|---|---|
| Store icon (128×128) | `public/icons/icon128.png` |
| Screenshots (1280×800) | `store/screenshot-1-homepage.png`, `store/screenshot-2-off-topic.png`, `store/screenshot-3-shorts.png`, `store/screenshot-4-popup.png` |
| Small promo tile (440×280) | `store/promo-small-440x280.png` |
| Marquee promo tile (1400×560, optional) | `store/promo-marquee-1400x560.png` |

### Additional fields
- Official URL / Homepage: `https://github.com/OriolSegarra/tube-focus-mode`
- Support URL: `https://github.com/OriolSegarra/tube-focus-mode/issues`

---

## Privacy practices tab

### Single purpose
```
Tube Focus Mode filters YouTube down to the videos a user chooses to focus on: it hides Shorts and the recommendations feed, and only lets through videos that are pinned, come from allowed channels, or match the user's own focus topics.
```

### Permission justification: storage
```
Saves the user's settings (focus topics, allowed channels, pinned videos, locked work hours, strictness threshold), their own TypeSafe API key, a local cache of topic scores per video ID so the same video is never checked twice, and a daily counter that enforces a spending cap.
```

### Permission justification: host permission (https://api.typesafe.ai/*)
```
Optional topic checks: when the user has turned them on and entered their own TypeSafe API key, the extension sends a video's title, channel name and description, plus the user's focus topics, to TypeSafe's Jev classification API to decide whether the video matches. This is the only external server the extension talks to.
```

### Justification: content script on youtube.com (if asked)
```
The extension's single purpose is to filter YouTube. The content script reads video titles and channels on youtube.com pages, blurs off-topic cards, blocks Shorts and shows a block screen on off-topic videos. It runs on youtube.com only.
```

### Are you using remote code?
**No.** All JavaScript is bundled in the package. The only network call returns a JSON score, never code.

### Data usage: tick these
- ☑ **Website content** (video titles, channel names and descriptions sent to TypeSafe for topic checks)
- ☑ **Authentication information** (the user's own TypeSafe API key, sent to TypeSafe to authorise each check)
- Leave everything else unticked (no personal info, health, financial, location, web history, user activity, personal communications).

### Certifications: tick all three
- I do not sell or transfer user data to third parties, outside of the approved use cases
- I do not use or transfer user data for purposes that are unrelated to my item's single purpose
- I do not use or transfer user data to determine creditworthiness or for lending purposes

### Privacy policy URL
```
https://github.com/OriolSegarra/tube-focus-mode/blob/main/PRIVACY.md
```
(Needs the repo to be public. If it isn't, host the same text on sintesi.studio.)

---

## Test instructions (for the reviewer)

```
Most features work without any account:
1. Install, open the extension popup and switch the top toggle on.
2. Visit https://www.youtube.com/shorts/ (any Short): a block screen appears and the Short does not play.
3. In the popup, add a channel under "Always allowed channels" (e.g. @lofigirl) and pin any video URL under "Pinned videos". Videos from that channel and the pinned video play normally; other videos show a block screen.

Optional topic checks (Jev) need a TypeSafe API key:
4. Paste this test key in "TypeSafe API key": <PASTE A LIMITED TEST KEY HERE>
5. Under "Topic allowlist", type "programming tutorials", click "Allow topic checks".
6. Open the YouTube homepage: programming videos stay sharp, the rest blur. Open an off-topic video: it shows a block screen.

The test key is limited and will be revoked after review.
```
