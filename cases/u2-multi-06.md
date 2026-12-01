# u2-multi-06

**Family:** several locators broken at once
**What was broken:** keyword list: the topic keyword block and the search condition tag list renamed
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.71

## The change Shaman made (locator lines only)

```diff
- return { by: "css", arg: ".topic-keyword-list" };
+ return { by: "css", arg: ".topic-keyword" };
- return { by: "css", arg: ".list-condition__tags" };
+ return { by: "css", arg: ".list-condition__body" };
```
