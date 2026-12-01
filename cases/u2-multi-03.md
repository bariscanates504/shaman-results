# u2-multi-03

**Family:** several locators broken at once
**What was broken:** spot list genre search: the genre trigger of the left navigation and the result item of the spot list changed
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.65

## The change Shaman made (locator lines only)

```diff
- arg: "js-leftnavi-genre-toggle",
+ arg: "js-leftnavi-genre-trigger",
- arg: "//article[@data-detail-url][1]//a[1]",
+ arg: "//div[@data-detail-url][1]//a[1]",
```
