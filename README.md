# Google Scholar-friendly author publications site

This is a static GitHub Pages website containing an index page and one HTML page per publication.

## Important metadata review completed

- The bibliographic titles, DOI values, journal/volume/issue/page details, and publisher PDF URLs were checked against the linked publisher records and PDFs.
- No residential address or other street-address information from the publisher PDFs has been copied into this site.
- Paper 8975 has a source discrepancy: its article landing page says it was published on 2024-11-20, while the PDF cover labels the issue as VOL. 33, NO. 08, 2026 and prints DOI `10.48047/jocaaa.2026.33.08.634`. Its publication date is intentionally omitted from its Google Scholar metadata pending publisher clarification.
- The site links to publisher-hosted PDFs rather than republishing PDF files. This avoids redistributing publisher files without checking rights.
- Google Scholar metadata improves discoverability but does not guarantee indexing.

## Deploy to GitHub Pages

1. Create a public GitHub repository, for example `academic-publications`.
2. Upload the **contents** of this folder (not the enclosing folder) to the repository root.
3. In GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. Your URL will usually be:
   `https://YOUR-GITHUB-USERNAME.github.io/academic-publications/`
7. Replace `YOUR-GITHUB-USERNAME.github.io/YOUR-REPOSITORY` in:
   - `index.html` canonical URL
   - every file under `papers/` canonical URL
   - `robots.txt`
   - `sitemap.xml`
8. Commit and push the changes.

If you use a project repository named `academic-publications`, set the canonical base URL to:
`https://YOUR-GITHUB-USERNAME.github.io/academic-publications/`

## Suggested post-deployment checks

- Open each of the 10 paper pages and verify publisher and PDF links.
- Confirm the pages are publicly accessible without login.
- Check `https://YOUR-GITHUB-USERNAME.github.io/academic-publications/robots.txt`.
- Check `https://YOUR-GITHUB-USERNAME.github.io/academic-publications/sitemap.xml`.
- Search Google Scholar by exact title after several weeks. Indexing is automated and cannot be forced.
- Keep the publisher record authoritative; correct any DOI or publication-date discrepancy with the publisher before changing metadata.

## Editing

Each article page is `papers/<paper-id>.html`. The `citation_*` tags are in the `<head>` section. Keep title, author, journal, year, DOI, page range, and PDF URL consistent with the authoritative publisher record.
