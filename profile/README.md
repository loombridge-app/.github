# LoomBridge

**Safe Shopify ↔ Etsy Migration & Real-Time Inventory Sync**

LoomBridge is a dedicated embedded Shopify application engineered to help independent sellers safely link existing Etsy listings with their Shopify catalog, validate Etsy Open API v3 listing compliance before syncing, and maintain accurate real-time inventory and fulfillment status across both platforms.

🌐 **Website:** [https://loombridge-app.github.io](https://loombridge-app.github.io)  
🔒 **Privacy Policy:** [https://loombridge-app.github.io/privacy.html](https://loombridge-app.github.io/privacy.html)  
📄 **Terms of Service:** [https://loombridge-app.github.io/terms.html](https://loombridge-app.github.io/terms.html)  
✉️ **Support & Contact:** [luca.panozzo13@gmail.com](mailto:luca.panozzo13@gmail.com)

---

## Core Capabilities

* **Zero-Duplicate SKU Linker (Dry-Run First):** Multi-pass matching between Shopify variants and active Etsy listings with an upfront diff preview so existing Etsy listings are linked safely without creating unwanted duplicates.
* **Etsy Compliance Pre-Flight Validator:** Checks processing profiles (`readiness_state_id`), shipping profiles, SKU uniqueness, and Shopify-to-Etsy 2-variation limits before any live write runs.
* **Idempotent CAS Inventory Sync & Overwrite Guardrails:** Webhook-driven stock sync with strict idempotency keys and default-locked price/title protection so Etsy SEO titles and margins stay intact.

---

## API Security & Data Commitments

* **Official APIs Only:** Uses only official Shopify GraphQL Admin API (`2026-10`) and Etsy Open API v3 OAuth 2.0 + PKCE (`S256`) endpoints. Never scrapes web pages or uses automated browser actions.
* **Zero Data Resale or AI Training:** Merchant and Etsy shop data is never sold, shared with third parties, or used to train machine learning or AI models.
* **Encryption & Purge on Disconnect:** All OAuth access and refresh tokens are encrypted at rest using authenticated symmetric encryption (Fernet) and automatically purged when a store disconnects or uninstalls.

---

> The term 'Etsy' is a trademark of Etsy, Inc. This application uses the Etsy API but is not endorsed or certified by Etsy.
