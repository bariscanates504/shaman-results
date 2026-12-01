# u2-kind-02

**Family:** locator kind changed (id / css / xpath)
**What was broken:** the detailed search anchor of the list became a link with a longer label (the test had switched to a link text)
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.49

## The change Shaman made (locator lines only)

```diff
- by: "partialLinkText",
- arg: '詳細条件を指定',
+ by: "id",
+ arg: "js-react-open-detailed-search-modal-anchor",
```
