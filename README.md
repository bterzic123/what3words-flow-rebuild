# Growth Audit — what3words

**Live:** https://bterzic123.github.io/what3words-flow-rebuild/
**Prototype only:** https://bterzic123.github.io/what3words-flow-rebuild/?view=proto

Five ranked ideas for what3words' first launch, plus a clickable prototype of the onboarding and Pro paywall rebuilt in what3words' own design. Three phones, one per audience: someone arriving from a Meta ad, someone saving favourite spots, and someone using it for work.

## The five ideas

| # | Idea | Screen | Expected effect |
| :-- | :-- | :-- | :-- |
| 1 | Open on what3words, not on a sign-up wall | Welcome | CR +8% · ARPU +17% |
| 2 | Ask what they will use it for, and name it on Pro | Paywall | CR +15–20% |
| 3 | Ask for notifications after Pro, not in the first second | The map | CR +10–15% |
| 4 | Make the wait read their answers back | Loader | CR +10–15% |
| 5 | Put 4.8 stars and Editors’ Choice next to the price | Paywall | CR +10–15% |

Impact ranges are Adapty's expected effect from teardowns and A/B tests across subscription apps, not measured lift for what3words. They are not additive.

## Where the facts come from

- Screens, copy, the house illustration, the seven Pro features and the prices (7 day free trial, 35,99 €/year, 4,19 €/month): the what3words iOS app, recorded for this audit in December 2026.
- 4.8 from 294K ratings, Editors’ Choice, “85% of UK emergency services”, the six uses and the quoted review: the UK App Store listing.
- £29.99/year and £3.49/month: what3words.com/products/pro.
- The three ads and the ~1,300 count: the what3words page in the Meta Ad Library.

## Run it locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/ (or http://localhost:8000/?view=proto for the prototype).
