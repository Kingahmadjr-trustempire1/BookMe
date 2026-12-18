# BOOKME — Book Anything, Anywhere

## Safe first upgrade package
This package contains eight files with unique names so Android file managers do not confuse `index.html` and `Index.html`. It preserves the six service pages and updates the main homepage/navigation.

## Files in this package
- `index.html` — lowercase GitHub Pages entry point; redirects to `Home.html`.
- `Home.html` — main BOOKME homepage.
- `Food.html`, `Ride.html`, `Travel.html`, `Houses.html`, `Talent.html` — service pages.
- `README.md` — project notes.

## IMPORTANT: Keep your existing `Index.html`
Your original capital-I `Index.html` is the BOOKME STAY page. It is intentionally NOT included here, so it cannot be overwritten by mistake. Keep that original file in your GitHub repository. The homepage links to `Index.html` for the Stay section.

## Publish safely
1. Back up your current GitHub repository before changing files.
2. Upload the eight files in this package to the repository root.
3. Do not delete or replace your existing capital-I `Index.html`.
4. Confirm that the repository contains both `index.html` (lowercase redirect) and `Index.html` (original Stay page). GitHub Pages distinguishes case in URLs, but some Android file managers may not.
5. Test the homepage and every service link after publishing.

## Launch status
This is a front-end demonstration. Search and booking flows are not connected to live inventory, a booking database, payment processing, identity verification, or provider dispatch. Do not accept customer payments or promise confirmed reservations until those systems are built and tested.
