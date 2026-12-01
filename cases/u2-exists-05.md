# u2-exists-05

**Family:** locator points to an element that no longer exists
**What was broken:** the condition links of the welcome-party LP: read as a list (an empty list never throws), asserted to contain one condition; its sibling example asserts the absence
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.49

## The change Shaman made (locator lines only)

```diff
- { by: "className", arg: "tokushu-sublist__link" },
+ { by: "className", arg: "tokushu-sublist__target" },
```
