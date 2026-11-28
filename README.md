# HostelShare

A responsive hostel item-sharing marketplace built with plain HTML, CSS and JavaScript.

## Run locally
1. Download or clone this repository.
2. Open `index.html` in a browser. No build step or dependencies are required.

## Deploy to GitHub + Vercel
1. Create a new GitHub repository named `hostelshare`.
2. Upload `index.html`, `README.md` and `vercel.json` to the repository root.
3. Go to https://vercel.com, sign in with GitHub and choose **Add New → Project**.
4. Import the `hostelshare` repository.
5. Keep the Framework Preset as **Other**. No build command is needed; set the output directory to `.` if prompted.
6. Click **Deploy**. Vercel will provide a public URL.

## Features
- Responsive landing page and item cards
- Search by item, description, owner, room or category
- Category and floor filters; price sorting
- Add item form with validation
- WhatsApp contact link for item owners
- LocalStorage persistence in the current browser

## Important demo limitation
This version is front-end only. Listings are stored in the browser's LocalStorage, so they are not shared across different students or devices. The included listings are sample data. For a real multi-user launch, connect a backend such as Supabase or Firebase, add authentication, and establish hostel-specific privacy and moderation rules. Use test contact numbers in sample listings and replace them with real details only with the owner's consent.
