# Vihaan & Ishita – Wedding Invitation

A single-page, mobile-first wedding invitation. No build step, no dependencies: just `index.html`.

## Deploy on Vercel (via GitHub)
1. Create a new repository on github.com (for example `wedding-invite`).
2. Click **Add file > Upload files**, drag in `index.html`, `vercel.json` and `README.md`, then **Commit changes**.
3. Go to vercel.com, sign in with GitHub, click **Add New > Project**, and import the repository.
4. Leave Framework Preset as **Other**, leave Build Command and Output Directory empty, and click **Deploy**.
5. Share the link Vercel gives you (like `wedding-invite.vercel.app`). You can add your own domain under **Settings > Domains**.

## Edit details
Open `index.html` and search for names, dates and places to change them.
The countdown target is the line starting `var T=new Date('2027-02-20T21:15:00+05:30')`.
Story captions, places and years are in the `var S=[...]` list.
