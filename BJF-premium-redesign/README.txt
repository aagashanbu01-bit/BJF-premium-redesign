BJF PREMIUM WEBSITE — PREVIEW GUIDE

1. Extract the ZIP file.
2. Open a terminal inside the extracted folder.
3. Run: python -m http.server 8000
4. Open: http://localhost:8000

PHONE PREVIEW
Connect your phone and computer to the same Wi-Fi. Find your computer's local IPv4 address, then open http://YOUR-IP:8000 on the phone.

IMPORTANT
- Keep the assets folder beside index.html; the site uses those files.
- GSAP animations and Google Fonts load from online CDNs, so an internet connection is needed for the full visual experience.
- On mobile, the hero video plays normally to reduce scroll-scrubbing performance issues. On desktop, the video is scrubbed by scrolling.
- Before publishing, replace the unverified address, hours, phone, map and review links in the BJF object near the top of the first script in index.html.
- Menu prices are intentionally marked for confirmation. Do not publish until the restaurant verifies its current menu and prices.

The folder can be deployed to Netlify, Vercel or another static web host.
