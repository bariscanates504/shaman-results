# u2-kind-06

**Family:** locator kind changed (id / css / xpath)
**What was broken:** the empty-review lead text (the test had switched to an exact text xpath with the old wording)
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.41

## The change Shaman made (locator lines only)

```diff
- by: "xpath",
- arg: "//p[text()=\"口コミはありません\"]",
+ by: "css",
+ arg: "#contents-review .contents-nodata__lead",
```
