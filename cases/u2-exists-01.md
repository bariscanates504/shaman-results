# u2-exists-01

**Family:** locator points to an element that no longer exists
**What was broken:** the course block of a rich restaurant: an existence check that must be true; the same step checks that the advertisement is absent (by design)
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.60

## The change Shaman made (locator lines only)

```diff
- arg: "rstdtl-top-plan",
+ arg: "rstdtl-top-course",
```
