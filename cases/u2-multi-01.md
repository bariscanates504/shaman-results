# u2-multi-01

**Family:** several locators broken at once
**What was broken:** keyword search to new-open sort: keyword input, new-open sort label and the new-open badge renamed in three components
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.69

## The change Shaman made (locator lines only)

```diff
- arg: "list-rst__new-open",
+ arg: "list-rst__newopen",
- return { by: "css", arg: "input[name='sk_keyword']" };
+ return { by: "css", arg: "input[name='sk']" };
- ? ".navi-rstlst__label--newopen"
+ ? ".navi-rstlst__label--new"
```
