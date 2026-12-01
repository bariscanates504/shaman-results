# u2-template-03

**Family:** locator template with parameters
**What was broken:** the selects of the detailed search modal: the stale template finds them by name instead of the accessible label
**Result:** ⚠️ fixed and green, but 1 of 1 locators differ from the answer key
**AI cost of the run:** $0.66

## The change Shaman made (locator lines only)

```diff
- arg: `//select[@name="${label}"]/option[text() = "${text}"]`,
+ arg: `//select[@aria-label="${label}"]/option[text() = "${text}"]`,
```
