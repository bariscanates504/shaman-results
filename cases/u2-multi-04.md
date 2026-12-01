# u2-multi-04

**Family:** several locators broken at once
**What was broken:** private room search: the search button label of the header and the private room line of the cassette changed
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.70

## The change Shaman made (locator lines only)

```diff
- arg: "list-rst__room-info",
+ arg: "list-rst__private-room-info",
- arg: "button[aria-label='この条件で検索']",
+ arg: "button[aria-label='検索']",
```
