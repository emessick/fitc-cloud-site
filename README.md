# FITC.CLOUD product site

Static site for https://fitc.cloud, served by GitHub Pages from the `main` branch.

## Editing

Pages are written in `_src/pages/`. The shared header, navigation and footer are defined once in `_src/site.json`. After a change, rebuild:

    python3 _src/build.py

That writes the HTML files at the repository root, plus `sitemap.xml` and `robots.txt`. Commit both the source and the built files. Styles are in `assets/site.css` and the small script in `assets/site.js`; the same two files are used by both FITC sites, so keep them in step.

## Notes

Sign-in links point to rms.fitc.cloud. Subdomains such as rms, togo and staging are separate apps and are not part of this repository.

Copy rules: US spelling, no client names and no prices without approval from Eddie.
