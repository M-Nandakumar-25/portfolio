Cloud + Backend Portfolio - Deployment Instructions (Cloudflare Pages / Netlify)
--------------------------------------------------------------------------

Files included:
- index.html
- style.css
- resume.pdf

Quick deploy (Netlify Drop):
1. Go to https://app.netlify.com/drop
2. Drag-and-drop the contents of this folder (index.html, style.css, resume.pdf)
3. Netlify will instantly host the site and give you a live URL.

Deploy on Cloudflare Pages via GitHub:
1. Create a GitHub repo named 'portfolio' and push these files
2. In Cloudflare dashboard -> Pages -> Create a project -> connect the repo
3. Build command: (leave blank)
4. Build directory: /
5. Deploy. Cloudflare provides HTTPS and a subdomain.

Notes:
- Replace placeholders (YOUR NAME, email) in index.html.
- Replace resume.pdf with your final resume.
- Update project links in the Projects section with your real GitHub/Live links.
