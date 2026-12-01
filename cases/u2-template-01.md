# u2-template-01

**Family:** locator template with parameters
**What was broken:** the data table head of the detail top got a new id; the row xpath is built from the row label at run time
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.63

## The change Shaman made (locator lines only)

```diff
- arg: `//*[@id="rst-data-body"]//th[text()="${dataName}"]/../td[1]`,
+ arg: `//*[@id="rst-data-head"]//th[text()="${dataName}"]/../td[1]`,
```
