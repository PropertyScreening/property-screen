# PROPERTY SCREEN — website update bundle

Replace these four files in the root of the existing `property-screen` GitHub repository:

- `index.html`
- `styles.css`
- `script.js`
- `customer-services.html`

## Upload
1. Extract this ZIP on your computer.
2. Open the existing GitHub repository.
3. Upload/replace the four files above in the repository root and commit.
4. Do not delete the existing images, logo SVGs, favicon, explainer MP4, caption file, or other service pages.
5. Test the homepage on desktop and mobile.

## Included changes
- Header has **Representative Login**, **Customer Portal**, and **Admin Login** access buttons with arrows.
- Representative wording replaces “Field Agent” in customer-facing website labels.
- Customer portal has separate Representative and Customer login panels and exactly four customer service cards in the approved order.
- Homepage always starts at the top on a fresh load/reopen rather than restoring the previous scroll position; in-page navigation remains active after load.
- Mobile vertical touch scrolling is preserved; the body no longer relies on `overflow-x: hidden`, which can create an unwanted scroll container.
- Reveal elements have a mobile scroll-listener fallback in addition to IntersectionObserver.

## Admin button behavior
The Admin Login button opens the private PROPERTY SCREEN operations spreadsheet. Google account sign-in and spreadsheet sharing permissions still protect the sheet. Share it only with authorised administrators; never set the sheet to “Anyone with the link.” This is not a separate custom OTP admin web app.

## Keep backend services private
Google Apps Script source, spreadsheet data, payment settings, OTP logic, and Drive evidence files remain in their existing Google services. Do not upload backend `.gs` files, customer records, UPI/payment references, OTPs, or admin-only documents to the public GitHub repository. A separate private backend map is supplied outside this ZIP.


## Final admin and customer portal updates
- Homepage Admin Login now opens the supplied PIN-protected Admin web app.
- After successful Admin Login, the dashboard shows **PROPERTY LOGIN SPREADSHEETS** and opens the private operations spreadsheet in a new tab.
- Customer Portal page no longer contains a Representative Login card. Representative Login remains on the main homepage as a separate entry point.
- Representative web-app URL is unchanged because the supplied URL is the same existing deployment.

### Representative login troubleshooting (desktop Chrome)
The representative deployment URL is kept as the canonical `https://script.google.com/macros/s/.../exec` address. If desktop Chrome shows “Sorry, unable to open the file at present” while the same link works on mobile, first open the canonical link in an Incognito window and sign in with the Google account that has access to the deployment. If it works in Incognito, the desktop Chrome profile/account or cached site data is the likely cause. If it fails in Incognito too, open the representative Apps Script project → Deploy → Manage deployments, confirm the deployment is active and set the intended access level, then copy the current Web app URL. Do not use the Apps Script Library URL as the login URL.

### Upload
Upload the updated `index.html` and `customer-services.html` to the same published GitHub Pages folder as the current site files. The Admin portal HTML reference is provided for the existing Apps Script project; do not upload it to the public website or replace Apps Script code without checking the current deployed project.
