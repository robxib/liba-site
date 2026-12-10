# LIBA site

Static site for LIBA (Drop 001). Built from the LIBA design canvas by `liba-site-build/build.py`.

- `index.html`: landing page
- `liba.html`: product page (served at `/liba`, colour via `?c=iswed|ahmar|abjad|blu`)
- `assets/`: images and video, file names carry a content hash (cached for a year)
- `fonts/`: Archivo variable (SIL Open Font License), self-hosted
- `vercel.json`: clean URLs, caching and security headers
