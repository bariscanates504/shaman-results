# u2-root-01

**Family:** component root changed
**What was broken:** the restaurant data container of the detail top was renamed; the steps read its titles and labels (children are unchanged)
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.51

## The change Shaman made (locator lines only)

```diff
- return { by: "id", arg: "contents-rst-data" };
+ return { by: "id", arg: "contents-rstdata" };
```
