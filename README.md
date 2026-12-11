# Vickie Fageol Insurance — Website

A static website (plain HTML + CSS, no build step) for Vickie Fageol Insurance, styled in the blue and gold of the VFI emblem. Ready for GitHub Pages.

## Publish on GitHub Pages

1. Upload **everything in this folder**, keeping the folder structure, to the root of your repository (for example `vickiefageol-hub/Insurance`). `index.html` must sit at the top level.
2. On GitHub, open the repository and go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*, then pick **main** and **/ (root)**. Click **Save**.
4. In a minute or two the site will be live at `https://<your-username>.github.io/<repo-name>/`.

### Custom domain (optional)
In **Settings → Pages → Custom domain**, enter your domain (for example `www.vickiefageolinsurance.com`), then add the DNS records GitHub shows you at your domain registrar. Tick **Enforce HTTPS** once it's available.

## Contact form
The form on `contact.html` sends messages to **vickie@vickiefageolinsurance.com** through FormSubmit (free, no account needed).
**The first time someone submits it**, FormSubmit sends a one-time activation email to that inbox. Click the link in it, and every message after that will arrive normally.

## Booking
`book.html` embeds the TidyCal calendar at `https://tidycal.com/vickiefageol/insurance-consultation`. To change it, search for that link in the HTML files and replace it.

## Files
| File | Page |
|---|---|
| `index.html` | Home |
| `about.html` | About Vickie |
| `indexed-universal-life.html`, `life-insurance.html`, `mortgage-protection.html`, `annuities.html`, `final-expense.html` | Coverage pages |
| `faq.html` | FAQ |
| `book.html` | Book a consultation |
| `contact.html` | Contact form |
| `privacy.html`, `disclosures.html` | Legal |
| `404.html` | Not-found page |
| `styles.css` | All colors, fonts and layout (brand colors are at the top) |
| `script.js` | Mobile menu |
| `assets/` | Logo and icons |

## Editing colors
Brand colors live at the top of `styles.css` under `:root` — sapphire blue (`--sapphire`), navy (`--navy-900`), and gold (`--gold`, `--gold-light`).

## Changing the phone number later
The phone number appears on every page in two forms. Use your editor's **Find & Replace in all files** (or GitHub's web editor file by file):
- `619-800-6423` → your new number as it should display
- `+16198006423` → your new number as digits with +1 (this powers the tap-to-call links)
