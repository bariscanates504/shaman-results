# u2-multiline-03

**Family:** locator written over several lines
**What was broken:** the SP LP area block heading after choosing an area: the stale locator spells it in half-width katakana; the same xpath on another line must stay
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.53

## The change Shaman made (locator lines only)

```diff
- arg: '//div[contains(@class, "tokushu-section")]//*[contains(text(),"ｴﾘｱから探す")]/../..',
+ arg: '//div[contains(@class, "tokushu-section")]//*[contains(text(),"エリアから探す")]/../..',
```
