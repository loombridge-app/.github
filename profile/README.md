# LoomBridge

**Real-Time Inventory Accuracy, Compliance Guardrails & Fulfillment Sync for Etsy & Shopify Sellers**

LoomBridge is an independently developed Etsy Open API v3 and Shopify embedded operations utility engineered to help independent sellers link existing Etsy listings safely without duplicates, validate Etsy processing profiles (`readiness_state_id`) and variation rules before syncing, prevent overselling with real-time stock synchronization, and return tracking numbers to Etsy buyers promptly.

🌐 **Website:** [https://getloombridge.com](https://getloombridge.com) *(Mirror: [https://loombridge-app.github.io](https://loombridge-app.github.io))*  
🔒 **Privacy Policy:** [https://getloombridge.com/privacy.html](https://getloombridge.com/privacy.html)  
📄 **Terms of Service:** [https://getloombridge.com/terms.html](https://getloombridge.com/terms.html)  
✉️ **Support & Contact:** [support@getloombridge.com](mailto:support@getloombridge.com)

---

## Core Capabilities

* **Zero-Duplicate SKU Linker (Dry-Run First):** Multi-pass matching between active Etsy listings and Shopify variants with an upfront diff preview so existing Etsy listings, reviews, and SEO stay intact.
* **Etsy Compliance Pre-Flight Validator:** Verifies `readiness_state_id` processing profiles, shipping profiles, SKU uniqueness, and Etsy's 2-variation cap before any live write runs.
* **Idempotent Inventory & Tracking Sync:** Real-time webhook stock updates with strict idempotency keys, default price/title protection locks, and automatic shipment tracking sync back to Etsy receipts.

---

## API Security & Independent Operations

* **First-Party Codebase Only:** Independently built and operated in Queensland, Australia. Credentials and tokens are never shared with or submitted on behalf of any third-party software vendor.
* **Official APIs Only:** Uses only official Etsy Open API v3 OAuth 2.0 + PKCE (`S256`) and Shopify GraphQL Admin API (`2026-10`) endpoints. Never scrapes web pages or uses automated browser actions.
* **Zero Data Resale or AI Training:** Merchant and Etsy shop data is never sold, leased, shared with third parties, or used to train machine learning or AI models.
* **Encryption & Purge on Disconnect:** All OAuth access and refresh tokens are encrypted at rest using authenticated symmetric encryption (Fernet) and automatically purged when a store disconnects or uninstalls.

---

> The term 'Etsy' is a trademark of Etsy, Inc. This application uses the Etsy API but is not endorsed or certified by Etsy.