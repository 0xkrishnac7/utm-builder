# utm builder 🔗

a free, no-signup UTM link builder made for KOL, creator and community campaigns.

**use it here → [0xkrishnac7.github.io/utm-builder](https://0xkrishnac7.github.io/utm-builder/)**

most campaign reports can't answer the only question that matters: *which creator brought the users who actually stayed?* that's usually because links were built by hand, with a different format each time. `KOL`, `kol`, `Kol_campaign` and `influencer` all end up as separate rows in your analytics.

this tool gives every creator a clean, consistent link in a few seconds.

## what it does
- builds a UTM link from your landing page, source, medium, campaign and creator handle
- cleans every value automatically: lowercase, hyphens, no spaces, no `@`
- removes old UTM tags already in the URL so you don't double-tag
- warns you when a KOL link has no creator handle (the most common mistake)
- **bulk mode:** paste a list of creators (one per line) and get all their links at once
- keeps a list of the links you make, and copies or downloads them as CSV for your tracker

everything runs in your browser. nothing is stored or sent anywhere.

## how to use it with a KOL campaign
1. pick one campaign name and stick to it (e.g. `futures-launch-dec26`)
2. make one link per creator, with their handle in **content**. got 20 creators? paste them all into **bulk mode**:
   ```
   cryptoxyz
   desitrader, youtube
   @BitBaba, x, thread-1
   ```
   each line is `handle, source, term`. source and term are optional
3. if a creator does more than one post, add the post in **term** (`video-1`, `thread-2`)
4. copy or download all links as CSV and paste them into your tracker
5. judge each creator on sign-ups and retained users from their link, not on views

## naming rules
the short version is below. the full version is in [naming-rules.md](naming-rules.md).

| tag | what it means | examples |
|---|---|---|
| `utm_source` | the platform | `x`, `youtube`, `telegram` |
| `utm_medium` | the type of traffic | `kol`, `community`, `paid` |
| `utm_campaign` | the campaign | `futures-launch-dec26` |
| `utm_content` | the creator | `cryptoxyz` |
| `utm_term` | the post or slot (optional) | `video-1` |

## pairs well with
- [kol-campaign-kit](https://github.com/0xkrishnac7/kol-campaign-kit): vetting checklist, outreach DMs, brief, tracker and report templates

## contribute
want another preset, or found a bug? open an issue or a PR.

---
made by [krishna](https://x.com/0xKrishnac7) · GTM for crypto, fintech & AI
