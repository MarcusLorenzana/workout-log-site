## Workout Logger Site

Static marketing site for IronStack, deployed on Cloudflare Pages.

## Support Form (Formspree)

This repo now includes:

- `support/index.html`: user-facing support page with a Formspree contact form

### Configuration

- Public contact email: `info@buildwithzana.com`.
- Support form endpoint: `https://formspree.io/f/xgolryej`.
- In the Formspree dashboard, set the notification recipient for form `xgolryej` to
  `info@buildwithzana.com` and complete any email verification Formspree requests.
  The recipient is configured in Formspree, not in the HTML form; changing the
  public contact links does not change submission delivery.
- Deploy the site to Cloudflare Pages after changing the HTML.

## Fitness guidance

- `fitness-guidance/index.html` provides English/Spanish information about the scope and limits of routines, Training Insights, estimates and optional set targets.
- Existing page footers link to this page. The app also contains short contextual explanations and a fuller Settings disclosure.
- The wording is an informational draft, not a liability waiver or a replacement for legal review. Obtain appropriate legal review before publishing it; it does not alter existing platform purchase terms.
- Source changes do not deploy the site. Publish through the existing Cloudflare Pages workflow when ready.
