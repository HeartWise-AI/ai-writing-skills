# cihr-project-grant-audit: OOXML recipes for tracked changes and comments

### Tracked Changes (for fixable issues)

Use the body-swap serialization approach for Word XML manipulation:
1. Parse document.xml with lxml
2. Modify the `<w:body>` element (add `<w:del>` and `<w:ins>` elements)
3. Serialize only the body: `etree.tostring(body, encoding='unicode')`
4. Replace the `<w:body>...</w:body>` region in the original XML string
5. This preserves namespace declarations that lxml would otherwise mangle

For text replacements that span multiple `<w:r>` elements:
- Collect all non-deleted runs, concatenate their text
- Find the match position in the concatenated string
- Map back to affected runs
- Remove affected runs, insert: before-text run + `<w:del>` + `<w:ins>` + after-text run

Use author "Claude (Audit)" and a fixed date for all changes.

### Comments (for judgment calls)

For issues requiring investigator review:
1. Add `<w:commentRangeStart>` before the target paragraph's first run
2. Add `<w:commentRangeEnd>` and `<w:commentReference>` after the last run
3. Add the comment text to `word/comments.xml`
4. Add the author to `word/people.xml` (check namespace prefix — may be `w15:` not `w:`)
5. Escape any `<` or `>` characters in comment text
