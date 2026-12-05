# muniukariuki.com

Personal site. Plain HTML and one stylesheet, no build step.

## Files

- `index.html` is the About page
- `writing.html` lists Substack posts (add new posts by hand)
- `cv.html` is the CV, with a print stylesheet for saving as PDF
- `style.css` holds all styling, including dark mode and print
- `CNAME` tells GitHub Pages the custom domain

## Preview locally

Open `index.html` in a browser.

## Deploy on GitHub Pages

The repo must be public for Pages on a free GitHub plan.

```sh
cd ~/Development/2026/muniukariuki.com
git init -b main
git add .
git commit -m "Initial site"
gh repo create muniu/muniukariuki.com --public --source=. --push
gh api -X POST repos/muniu/muniukariuki.com/pages -f "source[branch]=main" -f "source[path]=/"
```

## DNS at Truehost

For `muniukariuki.com`:

| Type  | Name | Value             |
|-------|------|-------------------|
| A     | @    | 185.199.108.153   |
| A     | @    | 185.199.109.153   |
| A     | @    | 185.199.110.153   |
| A     | @    | 185.199.111.153   |
| CNAME | www  | muniu.github.io   |

Once DNS resolves, open the repo's Settings, Pages, and tick "Enforce HTTPS".

For `muniukariuki.co.ke` and `muniu.co.ke`, use Truehost's domain forwarding to send both to `https://muniukariuki.com`.
