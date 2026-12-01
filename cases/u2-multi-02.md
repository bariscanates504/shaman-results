# u2-multi-02

**Family:** several locators broken at once
**What was broken:** SP list to detail: result link of the first restaurant, the detail info data block (page object) and the detail main container (component) renamed
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.93

## The change Shaman made (locator lines only)

```diff
- return { by: "id", arg: "rstdtl-main-contents" };
+ return { by: "id", arg: "main-contents" };
- arg: "[data-rst-id]:first-of-type .list-rst__link",
+ arg: "[data-rst-id]:first-of-type .js-open-rstdtl",
- arg: "js-rstinfo",
+ arg: "js-rst-info",
```
