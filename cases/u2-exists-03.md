# u2-exists-03

**Family:** locator points to an element that no longer exists
**What was broken:** the post-review button of an empty review block: an existence check that must be true
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.32

## The change Shaman made (locator lines only)

```diff
- by: "partialLinkText",
- arg: "最初の口コミを投稿",
+ by: "className",
+ arg: "contents-nodata__btn-target",
```
