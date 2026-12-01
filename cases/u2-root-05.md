# u2-root-05

**Family:** component root changed
**What was broken:** the global search header container was renamed; the step clicks the search button inside it
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.53

## The change Shaman made (locator lines only)

```diff
- return { by: "id", arg: "js-global-search-header" };
+ return { by: "id", arg: "js-global-header-search" };
```
