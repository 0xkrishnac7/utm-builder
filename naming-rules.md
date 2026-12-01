# UTM naming rules

consistent names are the whole point of UTMs. if one person types `KOL` and another types `influencer`, your report splits one channel into two and nobody trusts the numbers.

pin these rules in your team channel and send them with every creator brief.

## the 5 rules
1. **lowercase only.** analytics tools treat `X` and `x` as two different sources
2. **hyphens, never spaces or underscores.** `futures-launch`, not `futures launch` or `futures_launch`
3. **one name per thing, forever.** decide once if it's `x` or `twitter`, then never change it
4. **no personal data in links.** no emails, phone numbers or user IDs. UTMs show up in analytics, screenshots and shared links
5. **campaign names include the month.** `diwali-nov26` beats `diwali`, because next year you'll run diwali again

## source: where the click comes from
| use | not |
|---|---|
| `x` | `twitter`, `X`, `tw` |
| `youtube` | `yt`, `YouTube` |
| `telegram` | `tg` |
| `instagram` | `ig`, `insta` |
| `linkedin` | `li` |
| `discord` | `dc` |
| `newsletter` | the newsletter's name (put that in content) |
| `event` | the event's name (put that in campaign) |

## medium: the type of traffic
| medium | use it for |
|---|---|
| `kol` | paid or barter posts by creators and influencers |
| `community` | your own Telegram/Discord groups, ambassadors, city chapters |
| `social` | organic posts from your brand accounts |
| `paid` | ads you buy directly on a platform |
| `referral` | partner sites, listings, other brands |
| `email` | your own emails and newsletters |

## campaign: what you're promoting
format: `what-monthYY`

- `futures-launch-dec26`
- `diwali-nov26`
- `ibw-dec26`
- `token-listing-xyz-jan27`

## content: who or what drove the click
- for KOL campaigns: the creator's handle, without `@`, e.g. `cryptoxyz`
- for community: the city or group, e.g. `pune-chapter`
- for ads: the creative, e.g. `carousel-a`

## term: which post (optional)
use it when one creator does several posts in one campaign: `video-1`, `thread-2`, `story-3`.

## example
a creator called @CryptoXYZ posting a YouTube video for your December futures launch:

```
https://yourexchange.com/signup?utm_source=youtube&utm_medium=kol&utm_campaign=futures-launch-dec26&utm_content=cryptoxyz&utm_term=video-1
```

## before a campaign goes live
- [ ] every creator has their own link
- [ ] every link opens the right page on mobile
- [ ] links are logged in the tracker before the first post goes out
- [ ] if you shorten links, the shortener keeps the UTM tags (test one first)
