# u2-redesign-06

**Family:** screen redesign (3-5 locators)
**What was broken:** SP search form and list rebuilt: search terms button, keyword suggest box, submit control and cassette root all changed
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.94

## The change Shaman made (locator lines only)

```diff
- return { by: "css", arg: ".rst-cassette:nth-of-type(1)" };
+ return { by: "css", arg: ".list-rst:nth-of-type(1)" };
- arg: "suggest-keyword-only",
+ arg: "suggest-sk-only",
- arg: "js-keyword-input-done",
+ arg: "js-key-input-finish",
- arg: `#searchbtn-trend > button`,
+ arg: `#searchbtn-trend > input`,
- arg: ".p-rstlst-search-terms:not(.p-rstlst-search-terms--fixed) .p-rstlst-search-terms__detail-button span",
+ arg: ".p-rstlst-search-terms:not(.p-rstlst-search-terms--fixed) .p-rstlst-search-terms__detail-btn span",
```
