# Abervent website

New website design for **Abervent**, commercial ventilation cleaning in Aberdeen (founded 2013).

Plain static HTML and CSS. No build step and no frameworks. Open `index.html` in a browser, or host the folder on GitHub Pages, Netlify or any web server.

## Pages

| File | Page |
| --- | --- |
| `index.html` | Home |
| `kitchen-grease-extraction-cleaning.html` | Kitchen grease extraction cleaning |
| `general-supply-and-extract-cleaning.html` | General supply and extract cleaning |
| `laundry-extract-cleaning.html` | Laundry extract cleaning |
| `toilet-extract-cleaning.html` | Toilet extract cleaning |
| `our-extraction-equipment.html` | Our extraction equipment |
| `why-abervent.html` | Why Abervent |
| `contact.html` | Contact |

## Files

- `assets/css/style.css`: shared styles and animations. Page layout styles are inline on each element.
- `assets/images/`: equipment photos (AI generated) and the favicon.
- Fonts: Manrope (headings) and Inter (body), loaded from Google Fonts.

## Brand

| Colour | Hex | Use |
| --- | --- | --- |
| Deep navy | `#0B2A4A` | Header, footer, headings |
| Fresh teal | `#0E9A8B` | Icons, accents, airflow lines |
| Teal text | `#0A7468` | Small teal text (passes contrast) |
| Bright sky | `#E8F6F4` | Light section backgrounds |
| Warm amber | `#F2A33C` | Call to action buttons only |
| Soft grey | `#F4F6F8` | Page background, cards |
| Dark text | `#1A2B3C` | Body text |

Animations stop for visitors whose device asks for reduced motion.

## Publish on GitHub Pages

1. In the repo, go to **Settings > Pages**.
2. Under **Source**, pick **Deploy from a branch**, then branch `main` and folder `/ (root)`.
3. Save. The site goes live at `https://<your-user>.github.io/abervent/` in a minute or two.

## Notes

- This is a **concept demo** of a proposed redesign. The footer on every page says so.
- Reviews are real customer reviews from Abervent's current site and Yell profile, quoted word for word.
- The email shown is Abervent's current address (aldgordon@btinternet.com), because it works today. Swap it for a domain address such as hello@abervent.co.uk once that inbox exists.
- Legal links (terms, privacy, trading terms) were removed until Abervent supplies real wording. Add them back in the footer when ready.

## Still to do before going live

- **Forms:** the quote and contact forms are design only. Connect them to a form service (for example Formspree, Netlify Forms or Web3Forms) by setting the `action` on each `<form>`.
- **Photos:** the equipment photos are AI generated. Swap in real photos of the team and kit when you have them.
