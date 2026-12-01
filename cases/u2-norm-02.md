# u2-norm-02

**Family:** text normalisation (spaces, full-width characters)
**What was broken:** the SP LP condition block heading: the stale locator has an ideographic space (U+3000) inside the label
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.60

## The change Shaman made (locator lines only)

```diff
- arg: '//div[contains(@class, "tokushu-section")]//*[contains(text(),"こだわりの　条件から探す")]/../..',
+ arg: '//div[contains(@class, "tokushu-section")]//*[contains(text(),"こだわりの条件から探す")]/../..',
```
