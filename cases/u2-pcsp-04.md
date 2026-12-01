# u2-pcsp-04

**Family:** PC and smartphone variants
**What was broken:** SP cassette lunch budget icon label changed; the PC cassette has the same selector (must stay)
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.50

## The change Shaman made (locator lines only)

```diff
- arg: `i[aria-label="ランチの予算"] + span`,
+ arg: `i[aria-label="昼の予算"] + span`,
```
