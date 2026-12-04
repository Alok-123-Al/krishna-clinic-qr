# Krishna Clinic QR Catalogue

A static, single page catalogue template for Krishna Clinic in Cuttack, Odisha. It contains 10 medicine information cards, 25 procedure information cards, 3 illustrative general bed tariff cards, and 3 saline bottle products. Each of the 41 records has its own stable ID and detail link. Existing IDs and item links are retained for printed QR labels.

## Important review before publishing

This is a template, not a verified clinic service directory. Confirm the clinic identity and location, actual medicine stock and prices, every procedure's availability and descriptions, and all bed rates with the clinic before publishing. The bed amounts are illustrative placeholders. Procedure availability and prices are not confirmed. Medicine batch, expiry, manufacturer, and pack details are to be read from the actual supplied pack.

## Deploy to GitHub Pages

1. Put `index.html` at the root of the existing GitHub repository's Pages source branch (or configure Pages to use the folder containing it).
2. In GitHub, open **Settings > Pages** and select the intended branch and root folder, then save. For a project site, the public URL generally includes the repository name.
3. Wait for the Pages deployment to finish and open the published HTTPS URL. Test a known item link such as `?item=med-paracetamol-500` and an invalid ID such as `?item=not-a-real-item`.
4. Generate and print labels only from the deployed public HTTPS page. Printing is blocked on `file:`, HTTP, localhost, and private-network addresses. If the deployed URL changes, regenerate all labels.

## Price disclaimer

All listed prices are illustrative reference prices and are not confirmed clinic tariffs. Please verify actual prices with the clinic.

Medicine amounts assume the pack sizes stated on each medicine detail card. These values are reference examples, not clinic prices.

## Use

- Browse Medicines, Procedures & Operations, Bed Charges, and Saline Bottles.
- Search the current section and filter medicines or procedures by category.
- Open a card for details. Use **Print QR** for one entry, **Print section QR** for the selected section, or **Print all QR** for the full catalogue.
- QR generation uses QRCode.js from cdnjs and needs internet access. If the library does not load or QR generation fails, the page shows an error and does not start printing.

The print layout targets A4 paper with three columns, consistent label sizing, and page-break protection. Confirm print scaling is set to 100% and test a sample sheet before producing labels.

## Data and maintenance

Edit the `data` object in `index.html`. Keep IDs unique and URL-safe (`a-z`, `0-9`, and hyphens), and give every entry a non-empty name, category, description, price label, and detail fields. The page validates duplicate IDs and names plus required data at startup. All detail views display the clinic name and AB PM-JAY scheme heading. Prices should remain clearly marked as unverified until approved by the clinic.

There is no backend or admin panel. GitHub Pages serves the site as static HTML.
