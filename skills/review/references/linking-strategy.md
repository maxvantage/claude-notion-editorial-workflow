# Linking Strategy

Maintaining working links between wiki pages is critical for documentation health.

## Rules

1. **Always fetch before linking.** Before creating any page reference, fetch the target page to confirm it exists and get its current URL.

2. **Use the registry.** `notion-page-registry.md` maps page names to URLs. Consult it first; only fetch the page directly if it's not in the registry.

3. **Batch-create, then cross-link.** When publishing multiple interlinked pages in one session:
   - Create all pages first (with placeholder text where cross-links will go)
   - Update the registry with the new URLs
   - Do a second pass to insert cross-links using the now-known URLs

4. **Use the wiki's native link format.** If the ~~wiki supports internal page references (e.g., `<page url="...">Title</page>` in Notion), use that format instead of raw markdown links for page-to-page links.

## Cross-Link Maintenance

During review cycles, check that any internal links on the page still resolve. If a linked page has been moved or renamed, update the link and note it in the changelog.
