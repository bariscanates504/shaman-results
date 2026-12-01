# u2-kind-01

**Family:** locator kind changed (id / css / xpath)
**What was broken:** the welcome-party LP heading of the condition block was reworded; the container is found by that text
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.85

## The change Shaman made (locator lines only)

```diff
- arg: '//*[contains(text(), "こだわり条件から探す")]/ancestor::*[@class="tokushu-area"]',
+ arg: '//*[contains(text(), "こだわりの条件から探す")]/ancestor::*[@class="tokushu-area"]',
```
