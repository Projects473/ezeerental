# Ezee Car & Apartment Rental: website demo

A one-page car rental website for Ezee Car & Apartment Rental, Grenada. It works like a rental company site: a booking widget at the top, a fleet with specs and Select buttons, a step-by-step booking request with a live summary, and apartments offered as a secondary option (limited availability).

Built by Savvy Tech.

## View the templates

The same rental site comes in ten designs. Use the bar at the bottom of the page:

- **1–10**: jump to a template (Silversea, Regent, Grandium, Kanila, Original, CozyStay, LetsGo 1, LetsGo 2, Island Routes, Apple)
- **‹ ›** or the keyboard arrow keys: previous / next template
- **▶ Tour**: moves to the next template every 7 seconds

To link straight to one template, add its name to the address, for example `.../#style-kanila` or `.../#style-apple`.

Once Ezee picks a design, set it in `<html lang="en" data-style="signature">` at the top of `index.html` and delete the `<div class="switch">` and `<div class="tname">` blocks near the bottom.

## Put it online with GitHub Pages

1. Upload `index.html`, `README.md`, `.nojekyll` and the `img` folder to the repository.
2. In the repository, go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose **main** and **/ (root)**, then **Save**.
3. The site is live at `https://<your-username>.github.io/<repository>/` after a minute or two.

## Editing

Everything is in the `EDIT HERE` block near the bottom of `index.html`:

- **FLEET**: each vehicle's name, model, photo, seats, bags, doors, badge, features and class (`cat`: car, suv or van). Set `rate` to the daily price in US$ (for example `45`) and the site shows "From US$45 /day" and works out an estimated total. Leave it at `0` to show "Get a quote".
- **APTS**: the apartments (name, photo, size).
- **LOCS**: pick-up and return locations.
- **SITE.enquiryEmail**: the email address booking requests should go to.
- **Phone, WhatsApp, opening hours**: search the file for "to be added" and "to be confirmed".
- **Photos**: replace files in `img/` with Ezee's own, keeping the same names (1200 × 800 works well).

## Before going live

The fleet, specs, requirements (age, deposit, licence), extras, hours, airport hand-over and all contact details are sample content and must be confirmed with Ezee. Photos are placeholders from Unsplash (free to use under the Unsplash License) and should be replaced with Ezee's own cars and apartments.
