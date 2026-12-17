# Govt. Titumir College Research Club

Static website. Every page has its own address, for example `/courses/`, `/membership/`, `/higher-studies/`.

## Publish on GitHub Pages
1. Put all these files in the root of your repository (keep the folder names and the hidden `.nojekyll` file).
2. Repository **Settings > Pages > Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, folder = `/ (root)`.
3. Wait a minute. The site is at `https://USERNAME.github.io/REPO/` (or `https://USERNAME.github.io/` if the repo is named `USERNAME.github.io`).
4. Own domain: the `CNAME` file already contains `gtcrcbd.org`. Set the same domain in Settings > Pages and add the DNS records at your domain provider.

## Notes
- `404.html` is a copy of the site, so a link to a page that has no folder yet still opens correctly.
- The Admin screen (adding posts and courses) only works inside claude.ai. On GitHub the content is fixed until a new package is built.
- Pages built: home, about-club, guiding-minds, executive-committee, faq, contact, blog, publications, higher-studies, shop, membership, courses, course-research-methodology, course-data-analysis, course-academic-writing, post-what-is-research, post-s1, post-s2, post-s3, activities.
