# Prajwal & Bhagyshri — Wedding Invitation

A static wedding invitation website built with plain HTML, CSS and JavaScript.
It can be hosted directly on GitHub Pages. No build tools or external hosting are required.

## Files

- `index.html` — complete website
- `images/` — add your own gallery photographs here
- `music/` — optionally add a music file named `background.mp3`

## Personalise before publishing

1. Open `index.html`.
2. Find `const RSVP_PHONE = "91XXXXXXXXXX";` and replace it with your WhatsApp number in international format, digits only. For India, use `91` followed by the 10-digit number.
3. If you do not want RSVP messages directed to a specific number, leave the placeholder. WhatsApp will open with the message ready, and the guest can choose a recipient.
4. Add your photographs to the `images` folder using these exact filenames:
   - `photo1.jpg`
   - `photo2.jpg`
   - `photo3.jpg`
   - `photo4.jpg`
   - `photo5.jpg`
   - `photo6.jpg`
5. Optionally add a music file at `music/background.mp3`. Use music you have permission to use.
6. If the ceremony time is known, update the countdown date in the JavaScript.

## Publish with GitHub Pages

1. Create a public GitHub repository named `prajwal-bhagyshri-wedding`.
2. Upload `index.html`, the `images` folder, the `music` folder and this README to the repository root.
3. Open repository **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then click **Save**.
6. Wait a minute or two. GitHub will show your published website URL in the Pages section.

Your URL will be:
`https://YOUR-GITHUB-USERNAME.github.io/prajwal-bhagyshri-wedding/`

## Notes

- The map is embedded using a Google Maps search URL for the venue address. Check the pin before sharing.
- RSVP opens WhatsApp with a prefilled message. The guest must press Send. The website does not collect or store RSVP responses.
- All website files are served by GitHub Pages. Google Maps and WhatsApp open as external destinations when visitors choose those features.
- GitHub Pages repositories on the free plan generally need to be public.
- Only upload photos you have permission to share publicly.
