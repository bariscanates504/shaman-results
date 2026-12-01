# u2-kind-03

**Family:** locator kind changed (id / css / xpath)
**What was broken:** the map link of the left navigation changed its wording (the test had switched to an exact text xpath)
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.39

## The change Shaman made (locator lines only)

```diff
- arg: "//a[text()=\"地図でこのエリアを見る\"]",
+ arg: "//a[text()=\"このエリアを地図で見る\"]",
```
