# u2-root-03

**Family:** component root changed
**What was broken:** the SP detail tab bar container was renamed; the step clicks a tab inside it by its label
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.47

## The change Shaman made (locator lines only)

```diff
- return { by: "id", arg: "rstdtl_head_nav" };
+ return { by: "id", arg: "rstdtl_head_navi" };
```
