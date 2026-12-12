# Mist and Trails: Coming Soon Page

Coming soon page for [mistandtrails.com](https://mistandtrails.com), a travel company for mountains, historic places, beaches and holidays.

## Features

- Four animated scenes: Mountains, Heritage, Beaches and Holidays
- One scene per visit; each page refresh shows the next one
- Cursor and touch interaction
- "Coming Soon" watermark behind the company name
- Responsive on desktop, tablet and mobile
- Name, watermark and footer appear while the scene loads
- Reduced-motion support

## Tech

- A single `index.html` file (HTML, CSS, JavaScript and WebGL)
- Fonts (Gloock and Figtree) are embedded
- No build step, libraries or server-side code

## Deployment

1. Upload `index.html` to the root folder of your web hosting.
2. Point `mistandtrails.com` to that hosting and enable HTTPS.
3. Open the site and refresh a few times to check all four scenes.

## Editing

| What | Where in `index.html` |
| --- | --- |
| Company name and watermark | Both the `<h1>` tag and the `drawTitle()` function |
| Footer and contact details | The `<footer>` tag |
| Page title and description | The `<head>` section |

## Notes

- The last scene shown is saved in the visitor's browser (`localStorage`, key `mt-scene`).
- If WebGL is unavailable, visitors see the name, watermark and footer on a colour background.

## Credits

Digitised by **Brevto Innovations**

- Website: [www.brevtoinnovations.in](https://www.brevtoinnovations.in/)
- Email: [brevto.official@gmail.com](mailto:brevto.official@gmail.com)
- Phone: [+91 8700815189](tel:+918700815189)

© 2026 Mist and Trails
