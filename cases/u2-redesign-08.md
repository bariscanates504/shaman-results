# u2-redesign-08

**Family:** screen redesign (3-5 locators)
**What was broken:** area top list rebuilt: side column wrapper, cassette item and the lunch budget value element changed
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.75

## The change Shaman made (locator lines only)

```diff
- return { by: "css", arg: ".list-rst-item:nth-of-type(1)" };
+ return { by: "css", arg: ".list-rst:nth-of-type(1)" };
- arg: `i[aria-label="昼の予算"] + em`,
+ arg: `i[aria-label="昼の予算"] + span`,
- return { by: "id", arg: "column-side-inner" };
+ return { by: "id", arg: "column-side" };
```
