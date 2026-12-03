# AgriTest Lab

An experimental agricultural B2B marketplace website. The prototype focuses on sample dried hibiscus, dried ginger and sesame listings, and demonstrates buyer/supplier journeys and RFQs.

## Run locally

No build step or package installation is required. Serve this directory with any static web server, then open the local URL:

```bash
python3 -m http.server 8000
```

Visit <http://localhost:8000>. You can also use a static hosting preview such as GitHub Pages after enabling Pages for the repository.

## What the demo includes

- Responsive landing page with an animated, illustrative trade-route graphic.
- Product search, commodity filters, sample product detail pages and quotation-based product prompts.
- Buyer and supplier demo registration/sign-in stored in browser local storage.
- Buyer RFQ form and browser-local buyer dashboard records.
- Supplier sample product form and supplier dashboard status explainer.
- Prototype admin overview at `#admin` for inspecting local demo data.
- Contact form, FAQ, legal centre and cookie preference settings.
- Reduced-motion support and semantic navigation landmarks.

## Important prototype limitations

This is a front-end-only test version. It has no backend, database, secure authentication, server-side authorization, email delivery, supplier messaging, file upload, administrator protection, rate limiting, or real transaction workflow. Demo credentials and form data are stored in local browser storage and are not secure. Never enter real passwords, confidential business information, identity documents, or personal data. The admin screen is not protected and must not be used for real administration.

Listings, origins, accounts and RFQs are illustrative sample data. They do not represent real suppliers, inventory, prices, certifications, market statistics, or completed transactions. An account is not a verification. No payment, escrow or funds custody is implemented.

The legal pages are drafts for product discussion, not legal advice or evidence of compliance. Obtain qualified Nigerian legal review, including review of the Nigeria Data Protection Act 2023 implications, and counsel in relevant markets before launch.

## Production integration work required

Before using this as a real marketplace, add a backend and managed PostgreSQL database, trusted authentication, server-side role-based access control, schema validation, secure restricted document uploads, anti-abuse controls, privacy/retention tooling, audited verification workflows, and monitored email/messaging integrations. Keep secrets server-side. Integrate independent inspection, laboratory, logistics and certification providers only through appropriately authorised third parties.

## Images and fonts

Sample photographs are delivered from Unsplash image URLs. Review image-specific license and attribution requirements before commercial use and retain an asset register. Typography is loaded from Google Fonts (DM Sans and Manrope); an internet connection is needed for those fonts and remote images. A production deployment may self-host licensed assets for performance and privacy.
