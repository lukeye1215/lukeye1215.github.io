# lukeye1215.github.io

Personal site. Static HTML and CSS, no build step.

Every page has a `noindex` tag. Do not add a `robots.txt` that blocks crawlers: they must read the page to see the tag.

| File | Page |
|---|---|
| `index.html`, `en.html` | Home, Japanese and English |
| `projects/agent-signoff.html`, `projects/agent-signoff-en.html` | Project page, Japanese and English |
| `404.html` | Not found |
| `style.css`, `images/` | Shared styles and images |

Preview: `python3 -m http.server 8791 --bind 127.0.0.1`
