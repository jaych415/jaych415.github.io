# Jayesh Chaudhary’s portfolio

A compact, single-page portfolio with social links, work experience, education, and contact information. Built with semantic HTML and CSS; no build step, package installation, or JavaScript is required.

## Preview locally

From the repository root:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open <http://127.0.0.1:8000>. Stop the server with `Ctrl+C`. If the port is occupied, choose another port.

## Files and maintenance

- `index.html`: portfolio content and lightweight inline SVG social/contact icons.
- `style.css`: responsive layout, typography, and permanent Rustic Charm dark palette. Colors, font sizes, and spacing use CSS variables.
- `apple-touch-icon.png`: favicon and Apple touch icon.

Inter loads from Google Fonts with `display=swap`; the system font stack works when it is unavailable. Icons inherit the warm beige text color and rust orange hover color. No icon library, analytics, animation, or runtime dependency is used.

## GitHub Pages

The static site is served from the repository root. Local asset URLs are relative, supporting GitHub Pages project paths and custom domains. Existing repository-level Pages settings are unchanged. Nothing needs to be compiled before publishing.

## Review checklist

Check 375, 390, 768, 1024, and 1440px widths, social/contact links, keyboard focus, and the skip link. Confirm that long organization names and dates wrap without horizontal overflow. The page remains dark regardless of the operating system’s color preference.
