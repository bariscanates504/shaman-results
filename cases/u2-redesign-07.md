# u2-redesign-07

**Family:** screen redesign (3-5 locators)
**What was broken:** ranking TOP20 rebuilt: sidebar, main area and the title got ranking-specific names
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.77

## The change Shaman made (locator lines only)

```diff
- return { by: "css", arg: "div.rstlst-ranking-sidebar" };
+ return { by: "css", arg: "div.flexible-rstlst-sidebar" };
- return { by: "css", arg: ".rstlst-ranking-main" };
+ return { by: "css", arg: ".flexible-rstlst-main" };
- arg: "rstlst-ranking-title",
+ arg: "list-condition__title",
```
