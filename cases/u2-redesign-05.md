# u2-redesign-05

**Family:** screen redesign (3-5 locators)
**What was broken:** T-point list rebuilt: the side column got a navigation id, the budget values moved to the shared cassette budget markup
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $1.05

## The change Shaman made (locator lines only)

```diff
- arg: "list-rst__budget-lunch",
+ arg: "cpy-lunch-budget-val",
- arg: "list-rst__budget-dinner",
+ arg: "cpy-dinner-budget-val",
- return { by: "id", arg: "column-side-nav" };
+ return { by: "id", arg: "column-side" };
```
