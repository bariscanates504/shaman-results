# u2-multi-05

**Family:** several locators broken at once
**What was broken:** lunch budget search to detail: the lunch radio of the left navigation, the detail header container and the lunch price element changed
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.72

## The change Shaman made (locator lines only)

```diff
- return { by: "className", arg: "rdheader-info" };
+ return { by: "className", arg: "rdheader-info-wrap" };
- arg: `//*[@aria-label="Lunch"]/..//span[@class="rdheader-budget__price-target"]`,
+ arg: `//*[@aria-label="Lunch"]/..//a[@class="rdheader-budget__price-target"]`,
- arg: "label[for='RdoCosTp_lunch_sidebar']",
+ arg: "label[for='RdoCosTp_1_sidebar']",
```
