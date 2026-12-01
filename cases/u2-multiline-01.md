# u2-multiline-01

**Family:** locator written over several lines
**What was broken:** the reviewer name of the cassette review block renamed; the same class on the comment-and-author line is another use (must stay)
**Result:** ✅ fixed, same element as the last green run
**AI cost of the run:** $0.50

## The change Shaman made (locator lines only)

```diff
- arg: "list-rst__reviewer-name",
+ arg: "list-rst__author-name",
```
