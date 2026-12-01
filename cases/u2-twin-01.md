# u2-twin-01

**Family:** twin elements with the same shape, other label
**What was broken:** the genre row of the detail header: the stale locator reads the nearest-station row (same dt/dd shape, other label)
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.47

## The change Shaman made (locator lines only)

```diff
- arg: `//dt[text()="最寄り駅："]/../dd`,
+ arg: `//dt[text()="ジャンル："]/../dd`,
```
