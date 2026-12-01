# u2-norm-04

**Family:** text normalisation (spaces, full-width characters)
**What was broken:** the refine balloon of the search header: the stale locator has a no-break space (U+00A0) inside the accessible name
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.71

## The change Shaman made (locator lines only)

```diff
- arg: `ul[aria-label="詳細検索条件 入力欄"]`,
+ arg: `ul[aria-label="詳細検索条件入力欄"]`,
```
