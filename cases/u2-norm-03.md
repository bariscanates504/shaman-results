# u2-norm-03

**Family:** text normalisation (spaces, full-width characters)
**What was broken:** the dinner budget of the cassette: the stale locator has a trailing half-width space inside the attribute value
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.46

## The change Shaman made (locator lines only)

```diff
- arg: `i[aria-label="夜の予算 "] + span`,
+ arg: `i[aria-label="夜の予算"] + span`,
```
