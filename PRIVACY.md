# Privacy Policy & Data Protection Disclosure

**Extension Name:** PortalBridge Autofill  
**Version:** 3.0.0  
**Effective Date:** November 2026  
**Last Updated:** December 18, 2026  

---

## 1. Single Purpose Declaration
PortalBridge Autofill is an insurance agency productivity extension. Its sole purpose is to allow licensed insurance agents and customer service representatives (CSRs) to read insurance applications and client records (standard insurance application PDFs, policy declarations, spreadsheet/CSV schedules, loss history reports, pasted renewal emails/notes, and open agency screens) locally in browser memory and populate matching fields into insurance carrier rating portals, agency management systems, and fillable PDFs within the user's active browser window.

---

## 2. Privacy-First Data Handling, Zero-PII Form Mapping & Stateless ZDR Document OCR
* **Local-First Processing (Default):** Native fillable PDF reading (AcroForm/XFA extraction), spreadsheet/CSV parsing, email/note extraction, bundled quantized semantic matching (`Model2Vec` WebWorker in SidePanel RAM), pre-flight quality checks, open-page reading, and policyholder form population execute inside your browser (`ArrayBuffer` in RAM). Active session records remain in RAM with one-click clearing (`Clear`) and automatic inactivity wipe. If you explicitly choose to save a client for reuse (**Saved Clients**) or save domain defaults / selector links (**Saved Links**), those records are stored **only locally on your device in browser `IndexedDB`** (`PortalBridgeTeachDB`) and can be deleted at any time.
* **Stateless Zero-Data-Retention (ZDR) OCR for Scanned / Flattened PDF Pages:** When an uploaded PDF contains image-only, scanned, or complex flattened pages that cannot be read reliably from native form fields alone, PortalBridge may transmit rendered page images (and limited text hints on clean-text pages) over HTTPS to its stateless extraction Edge Function (`extract-pdf-vision`), which routes strictly through Zero-Data-Retention (ZDR) vision endpoints configured with zero retention and no model training (`zdr: true`, `data_collection: "deny"`). Document images and extracted responses are processed in memory, returned directly to your browser, and discarded immediately—never stored on PortalBridge servers or used to train AI models.
* **Optional Direct-to-Provider BYOK for Scanned PDFs:** If you enable **Scanned PDF OCR (Optional BYOK)** in **Settings (`⚙️`)** and supply your own API key (or your organization's custom Zero-Data-Retention endpoint), scanned page images transmit **directly from your browser to your configured provider endpoint** under your own agreement. PortalBridge developer infrastructure does not proxy, inspect, or store your API key or those images.
* **Zero Client Values Sent for Form Mapping & Live Privacy Receipt:** When reading open screens or matching unfamiliar web forms, **zero policyholder names, FEINs, VINs, addresses, phone numbers, emails, payrolls, revenue figures, driver records, or loss histories** are sent to external servers or AI models. Only redacted blank form labels, control attributes, and structural layout hashes (`[EMPTY]`/`[FILLED]` tokens only) are used. You can inspect the **Live Privacy Receipt** at any time via **Settings (`⚙️`) → Privacy** (`Values sent: 0 | Client bytes sent: 0` during form mapping).
* **Zero Personal Account Data:** PortalBridge does **not** require email signup, user profiles, passwords, IP logging, or geolocation tracking.
* **Stateless Mapping, Zero-PII Blueprints & Anonymous Cryptographic Seat Licensing:** When activating a license, resolving unmapped portal field layouts, or using **`⋯ → Fix Wrong Fields (AI)`** / manual box-fix confirmations, PortalBridge communicates with its Supabase Edge Functions strictly to:
  1. Verify cryptographic Ed25519 license keys against server UTC time and a hardware/browser-bound non-exportable WebCrypto ECDSA P-256 public key (`pb_licenses` / `pb_license_devices`), plus optional one-way SHA-256 hashed workspace identifiers (never raw URLs, agency PII, or client names) for anonymous abuse-prevention telemetry.
  2. Supply static insurance form schema rules, compile/cache **4-layer PII-redacted empty portal form labels/attributes** (`[EMPTY]`/`[FILLED]` structural tokens only — never input values, dynamic client `<select>` options, or policyholder data) statelessly (`portal_blueprints_cache`), record anonymized field-mapping votes/telemetry (`global_field_votes` / `global_mapping_telemetry`), and optionally notarize a 32-byte SHA-256 hash of local quality-check summaries (`notarize-eo-proof`) without transmitting PDF contents.
* **Opt-In Public Registry Enrichment:** Only when explicitly clicked by the user, PortalBridge queries public USDOT/MC carrier safety snapshots from the FMCSA registry (`safer.fmcsa.dot.gov`) using solely the public USDOT/MC identifier.
* **No Third-Party Analytics or Ads:** PortalBridge contains no advertising SDKs or behavioral analytics trackers.

---

## 3. Data Custody & Compliance Design
PortalBridge Autofill is designed to support insurance agency data-protection workflows:
* **Gramm-Leach-Bliley Act (GLBA):** Agencies retain local custody of saved client records inside browser storage; form mapping sends zero policyholder Non-Public Personal Information (NPI); scanned/flattened PDF pages (when processed via OCR) use stateless Zero-Data-Retention transmission with zero server storage.
* **HIPAA & State Privacy Acts:** Active submissions and saved client profiles remain isolated inside the user's local browser session/storage, with no persistent server-side client database.
* **Zero Server Retention:** Zero customer PDFs, client profiles, or policyholder records are stored on developer infrastructure.

---

## 4. Permissions & Script Disclosure
PortalBridge requests only the minimum Manifest V3 permissions required:
* **`sidePanel`:** Displays the persistent side-by-side workspace where agents load files, review extracted schedules, jump to empty required fields, and monitor autofill progress without covering the carrier portal.
* **`tabs`:** Used strictly locally in the browser to locate the active carrier or agency portal tab across windows and distinguish internal browser pages (`chrome://`). Zero browsing history is logged or transmitted.
* **`activeTab` & `scripting`:** Injects deterministic DOM value setters and main-world framework helpers into form controls and embedded rating frames on the active tab when explicitly initiated by the user.
* **`storage`:** Stores the local license session key, anonymous random `device_id`, UI preferences (theme, field-lock state, On-Page Quick Bar visibility, and optional user-entered BYOK API settings), cached zero-PII form blueprints, and local settings strictly inside `chrome.storage.local` (alongside on-device `IndexedDB` for user-saved **Saved Clients** and **Saved Links**).
* **`host_permissions: ["<all_urls>"]`:** Required so the extension can display its optional On-Page Quick Bar, maintain a lightweight zero-payload network-idle counter in the main world (`pb-main-world-boot.js` — counts active requests only and never reads URLs, headers, or request/response bodies) plus a closed shadow-root index so dynamic forms update reliably, and perform user-triggered reading/autofill across carrier, MGA, and agency portal domains (plus optional public FMCSA USDOT lookups).

---

## 5. Contact & Inquiries
If you have questions regarding this privacy disclosure, please contact:
* **Repository & Support Issues:** [https://github.com/sjinsuretech/Portal-Bridge/issues](https://github.com/sjinsuretech/Portal-Bridge/issues)
* **Source & Privacy Policy URL:** [https://github.com/sjinsuretech/Portal-Bridge/blob/main/PRIVACY.md](https://github.com/sjinsuretech/Portal-Bridge/blob/main/PRIVACY.md)
