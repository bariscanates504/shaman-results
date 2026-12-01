# u2-twin-02

**Family:** twin elements with the same shape, other label
**What was broken:** the dinner budget of the detail header: the stale locator reads the lunch budget
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.45

## The change Shaman made (locator lines only)

```diff
- arg: `//*[@aria-label="Lunch"]/..//a[@class="rdheader-budget__price-target"]`,
+ arg: `//*[@aria-label="Dinner"]/..//a[@class="rdheader-budget__price-target"]`,
```
