# u2-kind-05

**Family:** locator kind changed (id / css / xpath)
**What was broken:** the "show more" control of a long review was reworded
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.50

## The change Shaman made (locator lines only)

```diff
- by: "xpath",
- arg: `//div[contains(@data-is-review-detail,"true")]/span[contains(text(),"続きを読む")]`,
+ by: "css",
+ arg: ".js-show-review-item[data-is-review-detail='true'] > .rvw-showall-trigger__target",
```
