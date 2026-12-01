# u2-kind-04

**Family:** locator kind changed (id / css / xpath)
**What was broken:** the search button of the detailed search modal (the test had switched to an accessible-name css selector)
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.66

## The change Shaman made (locator lines only)

```diff
- arg: 'button[aria-label="この条件で検索する"]',
+ arg: "button.rstlst-detailed-search-modal__submit-button",
```
