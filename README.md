# 25th Street Recording website

A static site built with Astro. Every page is plain HTML at build time, so it loads fast and search engines read it without running scripts.

## Run it

```
npm install
npm run dev      # local preview at http://localhost:4321
npm run build    # production build into dist/
```

## Pages

| Address | Page |
|---|---|
| `/` | Home |
| `/studios` | Rooms |
| `/about` | About |
| `/contact` | Contact, tours and the session inquiry form |
| `/guide` | Guidebook (FAQ) |
| `/services` | Services |
| `/mastering` | Mastering |
| `/privacy-policy`, `/terms` | Privacy Policy and Terms, carried over word for word |
| `/thanks`, `/404` | Form confirmation and not-found pages |

The addresses match the current site, so existing search rankings and links carry over.

## What is already built in

- Title, description, canonical address and social share tags on every page
- Local business data (name, address, phone, email, social profiles) on every page
- FAQ data on the Guidebook and Mastering pages
- Sitemap at `/sitemap-index.xml` and `robots.txt`
- Photos converted to WebP in two sizes and lazy loaded; fonts hosted with the site
- Session inquiry and newsletter forms set up for Netlify Forms, with a spam trap
- Video loads from YouTube only when the visitor presses play
- Google Analytics hooks: page views, form sent, phone tapped, email tapped, video played. They switch on when `PUBLIC_GA_ID` is set.
- Phones: a Menu button, a fixed Call / Book bar at the bottom of the screen, tighter spacing, tap-to-call and tap-for-directions links
- `netlify.toml` with the build command, long caching for images, and redirects for `/home` and `/cart`

## Accounts to create in the studio's name

Create each with a studio-owned email address, then add New Shirt as an admin or collaborator.

1. **Google account** for the studio, if one does not already own its Google Business Profile.
2. **GitHub** account or organization. The site code lives here.
3. **Netlify** team, connected to the GitHub repo. The Google Analytics ID is already set in `netlify.toml`.
4. **Google Analytics 4** property. It gives the measurement ID for step 3.
5. **Google Search Console** property for `25thstreetrecording.com`, verified through the domain's DNS. Submit the sitemap.
6. **Newsletter service** for the sign-up list, if the studio wants sign-ups to go straight into one. Until then Netlify collects them.

In Netlify, turn on form notifications so inquiries are emailed to the studio.

## Going live

1. Deploy to Netlify and review on the preview address.
2. Check both forms arrive by email.
3. Point the domain's DNS at Netlify. This is the step that replaces the current site.
4. Confirm the site in Search Console and submit the sitemap.

## Still to supply

- **A link to read the studio's Google reviews.** The site only has the "leave a review" link.
- **More gallery photos.** The home gallery shows 6; the current site shows about 50.
