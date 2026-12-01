# u2-twin-06

**Family:** twin elements with the same shape, other label
**What was broken:** the seat list heading: the stale locator reads the first seat type heading
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.50

## The change Shaman made (locator lines only)

```diff
- arg: "c-heading3__title",
+ arg: "rstdtl-heading__title",
```
