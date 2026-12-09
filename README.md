# ScamLens

**Paste a suspicious message. See exactly why it looks like a scam.**

ScamLens is a fully client-side web tool for SafeSpace Hacks. Paste a suspicious text, email, or chat message and it:

- highlights the exact red-flag phrases — urgency and deadlines, requests for passwords/codes/card details, pressure to pay "fees", prize claims, threats, secrecy, money-mule offers;
- inspects links for look-alike brand domains, link shorteners, unencrypted `http://`, punycode, and raw IP addresses;
- gives a red-flag score and level **with the evidence for every point** — no black-box verdicts;
- ends with a "what to do instead" checklist matched to the tricks found in that message.

## Privacy: 100% on-device

The entire analysis runs in the browser from this single page. Nothing pasted is sent to a server, stored, or tracked — there are no external requests at all, so it works fully offline. A tool for checking suspicious messages should never become a privacy risk itself.

## Try it

- Live demo: https://rongt9161-oss.github.io/safespace-scamlens/
- One-click samples for judges (deep links):
  - Bank impersonation: `?sample=1` · Delivery-fee scam: `?sample=2` · Prize scam: `?sample=3` · Phishing email: `?sample=4` · Normal message (control): `?sample=5`

## Run it locally

No build step, no dependencies. Download `index.html` and open it in any browser — or serve the folder with any static server:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## How it works

A transparent rule engine (plain JavaScript in `index.html`): each red-flag category has a point value and a set of phrase patterns; each category counts once per message. Link findings add their own points. Scores map to four plain-language levels, from "No red flags found" to "High risk". Every flag quotes the phrase that triggered it, with a plain-language explanation.

## Honest limitations

Rule-based means it can miss novel scams written to avoid known phrases — "no red flags found" is never a guarantee of safety. It reads only the words you paste: it cannot verify senders, phone numbers, or where a link really leads. When money or an account is at stake, always verify through the organization's official app or the number on the back of your card.

## Credits

- Built for [SafeSpace Hacks](https://safespace-hacks.devpost.com/) (Devpost), December 2026.
- No third-party libraries, frameworks, fonts, or assets — vanilla HTML/CSS/JavaScript only, written for this event.
- AI assistance: the project was designed and built with the help of an AI coding assistant (Muse); all sample messages are synthetic and written for this project.
- License: MIT.
