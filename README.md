# Academic publications website

Public GitHub Pages site for Gaurav Kumar Sinha.

## Included
- Searchable homepage with all 10 publication records and abstract previews.
- 10 individual publication pages with publisher-sourced abstracts, author, year/date, journal, volume/issue, pages, DOI, keywords and citation metadata.
- Highwire-style `citation_*` metadata in each page head.
- Schema.org `ScholarlyArticle` JSON-LD on each individual record.
- BibTeX and RIS citation exports for each paper.
- Sitemap and robots.txt configured for `https://gauravssinha.github.io/academic-publications`.
- Author-version full-text PDFs in `papers/<id>.pdf`, referenced by `citation_pdf_url` (Google Scholar requires the PDF in the same folder as the abstract page).
- Direct links to publisher article records and publisher-hosted PDFs.

## Deploy/update on GitHub Pages
1. Extract the ZIP.
2. In the `academic-publications` repository, choose **Add file → Upload files**.
3. Upload all contents of this folder, keeping `index.html`, `papers/`, `citations/`, `assets/` and `.nojekyll` at the repository root. `.nojekyll` is a hidden file (Cmd+Shift+. shows it in Finder).
4. Commit the changes to `main`.
5. GitHub Pages should redeploy automatically.

## Search Console
After deployment:
1. Add the GitHub Pages URL as a URL-prefix property in Google Search Console.
2. Complete the offered verification method.
3. Submit `https://gauravssinha.github.io/academic-publications/sitemap.xml`.
4. Use URL Inspection for the homepage and each individual paper page; request indexing where offered.
5. Check crawl/index coverage and resolve any reported errors.

Search Console is a discovery/diagnostic aid. It does not control Google Scholar inclusion. Google Scholar crawls and indexes independently.

## Bibliographic accuracy
Paper 8975 is presented with the 2024 publication date shown on its publisher landing page (2024-11-20), as requested. Its DOI string is retained as printed in the linked publisher PDF.

The four JoCAAA DOIs (8972–8975) did not resolve at doi.org when checked on 2026-12-22, so they are shown as plain text and omitted from `citation_doi`. Restore the links if the publisher registers them. Confirm any DOI/date inconsistency with the publisher if you want the publisher's metadata corrected.

## Privacy
The personal address printed in some publisher PDFs is not reproduced in this website's HTML or structured metadata.
