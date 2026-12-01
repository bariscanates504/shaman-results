# u2-root-02

**Family:** component root changed
**What was broken:** the main column of the detail top was renamed; the step reads the shop name row of the data table inside it
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.55

## The change Shaman made (locator lines only)

```diff
- return { by: "id", arg: "column-main-area" };
+ return { by: "id", arg: "column-main" };
```
