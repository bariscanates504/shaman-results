# u2-exists-02

**Family:** locator points to an element that no longer exists
**What was broken:** the map of the nearby-restaurants tab: an existence check that must be true; the same step then reads the nearby restaurant names
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.43

## The change Shaman made (locator lines only)

```diff
- arg: "map-canvas",
+ arg: "map_canvas",
```
