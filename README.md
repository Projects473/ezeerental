# Ezee Car & Apartment Rental: website demo

A one-page website demo for Ezee Car & Apartment Rental, Grenada. Apartments lead the site, with car rental as an add-on. Ten design templates to switch between.

Built by Savvy Tech.

## View the templates

Open the site and use the bar at the bottom of the page:

- **1–10**: jump to a template (Silversea, Regent, Grandium, Kanila, Original, CozyStay, LetsGo 1, LetsGo 2, Island Routes, Apple)
- **‹ ›** or the keyboard arrow keys: previous / next template
- **▶ Tour**: moves to the next template every 7 seconds

To link straight to one template, add its name to the address, for example `.../#style-kanila` or `.../#style-apple`.

## Put it online with GitHub Pages

1. Create a new repository on GitHub (for example `ezee-demo`) and upload everything in this folder, keeping the `img` folder.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose **main** and **/ (root)**, then **Save**.
4. After a minute or two the site is live at `https://<your-username>.github.io/ezee-demo/`.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole site: content, styles and scripts |
| `img/` | Placeholder photos (Unsplash) |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Editing

- **Apartments**: near the bottom of `index.html`, edit the `STAYS` list: name, main photo (`img`), extra photos for the thumbnail strip (`g`), bedrooms, bathrooms, guests, filter groups (`k`: couple, family, long) and description. Set `rate` to e.g. `'From US$120 / night'` to replace "Request a nightly rate".
- **Cars (the add-on)**: edit the `FLEET` list the same way.
- **Amenities**: edit the list in the "Inside the apartments" section of `index.html`.
- **Booking email**: set `enquiryEmail` in `var SITE={enquiryEmail:'',formEndpoint:''}` so enquiries open addressed to Ezee.
- **Phone, WhatsApp, email**: search the file for "to be added".
- **Photos**: replace files in `img/` with Ezee's own, keeping the same names (1200 × 800 works well).

## Before going live

The apartment types, amenities, fleet, airport hand-over, driving-permit help and all contact details are sample content and must be confirmed with Ezee. Photos are placeholders from Unsplash (free to use under the Unsplash License) and should be replaced with Ezee's own cars and apartments.
