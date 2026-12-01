# u2-twin-05

**Family:** twin elements with the same shape, other label
**What was broken:** the review-count sort label: the stale locator is the new-open sort label, so the list is sorted the wrong way
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.47

## The change Shaman made (locator lines only)

```diff
- ? ".navi-rstlst__label--new"
+ ? ".navi-rstlst__label--review"
```
