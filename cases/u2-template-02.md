# u2-template-02

**Family:** locator template with parameters
**What was broken:** the sub tab list of the detail tab bar became an unordered list; the xpath is built from tab and sub tab names
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.59

## The change Shaman made (locator lines only)

```diff
- arg: `//span[text()="${tabName}"]/../../ul//*[contains(text(),"${subTabName}")]`,
+ arg: `//span[text()="${tabName}"]/../../ol//*[contains(text(),"${subTabName}")]`,
```
