# u2-template-04

**Family:** locator template with parameters
**What was broken:** the distance select of the left navigation was renamed; the option xpath is built from the distance at run time
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.47

## The change Shaman made (locator lines only)

```diff
- arg: `//select[contains(@class, 'js-distance-submit')]/option[contains(text(), "${arg["距離"]}")]`,
+ arg: `//select[contains(@class, 'js-radius-submit')]/option[contains(text(), "${arg["距離"]}")]`,
```
