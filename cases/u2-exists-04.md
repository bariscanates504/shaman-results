# u2-exists-04

**Family:** locator points to an element that no longer exists
**What was broken:** the large post-photo button of the photo list: an existence check; the small button text is a substring of the large one
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.60

## The change Shaman made (locator lines only)

```diff
- by: "partialLinkText",
- arg: "写真を追加する",
+ by: "xpath",
+ arg: '//a[normalize-space()="写真を投稿する"]',
```
