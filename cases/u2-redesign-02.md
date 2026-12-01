# u2-redesign-02

**Family:** screen redesign (3-5 locators)
**What was broken:** seat tab rebuilt: tab bar container renamed, main column of the seat tab given its own id, seat headings follow a new naming
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.90

## The change Shaman made (locator lines only)

```diff
- return { by: "id", arg: "rstdtl-navi-container" };
+ return { by: "id", arg: "rstdtl-navi-wrap" };
- return { by: "id", arg: "rstdtl-table-main" };
+ return { by: "id", arg: "column-main" };
- arg: "c-heading3-title",
+ arg: "c-heading3__title",
```
