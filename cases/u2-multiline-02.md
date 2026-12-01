# u2-multiline-02

**Family:** locator written over several lines
**What was broken:** the area trigger used when navigating to a prefecture renamed; two other uses of the same id literal (area filter, distance) must stay
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.55

## The change Shaman made (locator lines only)

```diff
- arg: "js-leftnavi-area-toggle",
+ arg: "js-leftnavi-area-trigger",
```
