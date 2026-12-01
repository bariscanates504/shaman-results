# u2-twin-04

**Family:** twin elements with the same shape, other label
**What was broken:** the shop name in the detail header: the stale locator reads the alias next to it
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.56

## The change Shaman made (locator lines only)

```diff
- arg: "alias",
+ arg: "display-name",
```
