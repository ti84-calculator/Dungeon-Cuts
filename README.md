# Dungeon Cuts — Simple sign-up prototype

This version has only:
- First name
- Last name
- Service acknowledgement checkbox

## Make submissions accessible in Google Forms

The website is not connected to Google Forms yet. To make real submissions appear in a response dashboard:

1. Sign in to the Google account that should own the responses.
2. Create a Google Form at https://forms.google.com.
3. Add exactly three required questions:
   - First name (Short answer)
   - Last name (Short answer)
   - Service acknowledgement (Checkbox; required). Use the acknowledgement text shown on the website.
4. In Google Forms, open the Responses tab. Choose the green Sheets icon to create a linked Google Sheet. The form owner can view submissions in Forms and Sheets.
5. To embed the form, click Send → <> Embed HTML and copy the iframe URL. Replace the custom HTML form with the Google Forms iframe, or provide the form link and we can integrate the embed in this page.
6. Test a submission yourself and confirm it appears in the Responses tab before publishing.

A Google Form embed is the simplest reliable way to collect entries without building a database. The Google Form itself will be hosted by Google, while this website can be hosted by Vercel.

## Important notes

- With only first and last name, the shop cannot contact a customer unless it already knows who they are or the customer contacts the shop. If the shop needs to reach new customers, add an optional phone/email field or give clear instructions for customers to contact the shop after submitting.
- The acknowledgement is not a blanket "you cannot sue" waiver. A checkbox cannot automatically remove a person's legal rights or excuse negligence. Have the business owner and a qualified local attorney review any actual liability waiver.
- For clients under 18, get any required parent/guardian permission directly from the parent or guardian before the service. Do not rely on a minor's checkbox alone.
- This is a prototype until the Google Form is connected. The current submit button only shows a preview message; it does not transmit or store entries.

## Deploying
Upload `index.html`, `styles.css`, `script.js`, and this README to a GitHub repository and import it into Vercel. For a business website, check the hosting provider's current commercial-use terms.


## Google Forms connection

The website now embeds the Google Form supplied for Dungeon Cuts using its public
`viewform` URL with `embedded=true`. Customers submit through Google Forms, not
through the website's old preview-only form.

To review submissions:
1. Sign in to the Google account that owns the form.
2. Open the form in Google Forms.
3. Select **Responses** to view submissions.
4. Use the green Sheets icon in **Responses** if you want responses in a spreadsheet.

Before publishing, open the website preview and submit a test response. Confirm
that the test appears in the form's **Responses** tab. Make sure the form's
questions and required settings match what the shop intends to collect.
