# u2-twin-03

**Family:** twin elements with the same shape, other label
**What was broken:** the breadcrumb of the detail page: the stale locator reads only the current-page item
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.54

## The change Shaman made (locator lines only)

```diff
- arg: '//*[@id="location-breadcrumbs-wrap"]/ol/li[last()]',
+ arg: '//*[@id="location-breadcrumbs-wrap"]/ol',
```
