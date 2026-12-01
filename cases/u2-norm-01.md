# u2-norm-01

**Family:** text normalisation (spaces, full-width characters)
**What was broken:** the nearest-station label of the detail header: the stale locator spells it without the okurigana (最寄駅)
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.67

## The change Shaman made (locator lines only)

```diff
- arg: `//dt[text()="最寄駅："]/../dd`,
+ arg: `//dt[text()="最寄り駅："]/../dd`,
```
