# Dr. Pooja's Homeopathy & Aesthetic Clinic — Vercel deployment package

This is a static HTML website prepared from the Google Stitch export.

## Pages
- `/` — Home
- `/about/` — About Dr. Pooja
- `/services/` — Services & Treatments
- `/gallery/` — Clinic Gallery
- `/contact/` — Contact & Appointment
- `/blog/` — Health & Beauty Knowledge

Desktop Stitch layouts are used on wider screens; corresponding mobile Stitch layouts are loaded on screens 767px wide or narrower.

## Before publishing
1. Confirm that the WhatsApp number embedded in the Stitch export (`918866561966`) is the correct clinic number.
2. Check all text, qualifications, clinic address, timings, treatment descriptions and photographs.
3. Test every navigation link and WhatsApp button on desktop and mobile.
4. Tailwind CSS and Google Fonts are loaded from external CDNs, so an internet connection is needed for those resources.

## Deploy with GitHub + Vercel
1. Extract this ZIP on your computer.
2. Create a new GitHub repository, for example `dr-pooja-clinic-website`.
3. Upload the **contents** of this folder to the repository root (not the enclosing folder).
4. Open https://vercel.com/ and sign in using GitHub.
5. Select **Add New → Project**, then import `dr-pooja-clinic-website`.
6. Framework Preset: **Other**.
7. Root Directory: `./`
8. Build Command: leave blank.
9. Output Directory: leave blank (or `.` if Vercel requires a value).
10. Select **Deploy**.
11. Vercel will provide a free `*.vercel.app` address.

No paid domain is required.

## Updating the website
Edit the relevant `index.html` or replace images in `assets/`, commit and push to GitHub. Vercel will redeploy automatically.
