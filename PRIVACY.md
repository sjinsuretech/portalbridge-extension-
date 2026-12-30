# Privacy Policy & Data Protection Disclosure

**Extension Name:** PortalBridge Autofill  
**Version:** 3.4.0  
**Effective Date:** November 2026  
**Last Updated:** December 30, 2026  

---

## 1. Single Purpose Declaration
PortalBridge Autofill is an insurance agency productivity extension. Its sole purpose is to help licensed insurance agents and agency staff read client insurance documents and records (insurance application PDFs, policy declarations, Excel/CSV schedules, loss history reports, pasted renewal emails/notes, and open agency screens) locally on their computer and fill matching boxes in insurance carrier quote portals, agency management systems, and blank fillable PDFs inside the user's active browser window.

---

## 2. Encrypted, Zero-Retention, No AI Training + Strict Local Mode
* **Local-First Architecture & Volatile Session Memory:** Digital/fillable PDF parsing (AcroForm/XFA via bundled offline Mozilla PDF.js), Excel/CSV schedule parsing, email/note extraction, bundled local semantic matching (`Model2Vec` inside the browser), quality checks (such as VIN check-digit validation, unit-sanity checks, multi-client list protection, and pre-flight E&O audit rules), open-screen copying, and form autofill execute locally inside browser memory (`chrome.storage.session`). Active client data stays temporary in memory with one-click clearing (**Clear**) and automatic inactivity wipe after 30 minutes (`chrome.alarms`). If you explicitly choose to save a client (**Saved**) or save portal fixes (**Fix a Missed Box**), those records are encrypted locally on your device using browser-bound WebCrypto AES-256-GCM (`IndexedDB` / `chrome.storage.local`) and can be deleted individually or wiped at once (**Clear All Saved Clients**).
* **Consented Cloud Zero-Data-Retention (ZDR) AI for High-Accuracy PDF Extraction & Form Mapping:**
  * With your explicit consent (**Read Safely with AI (Once)** or **Allow for This Session**), PortalBridge can route PDF pages/text (up to 100 pages) to our stateless extraction endpoint (`extract-pdf-vision`) for high-accuracy extraction of scanned documents, complex multi-column tables, and schedules.
  * When matching unfamiliar carrier portal layouts, resolving missed fields, or matching complex dropdown options (`map-portal-fields`), PortalBridge sends blank form box labels, control types, structural page outlines, and non-PII fact labels/types (and only the specific option-match metadata required when a local dropdown match fails, accurately reported in your live **Privacy Proof** receipt).
  * All Cloud AI endpoints route strictly over encrypted HTTPS through contracted US/EU Zero-Data-Retention (ZDR) providers configured with `zdr: true`, `data_collection: "deny"`, and `require_parameters: true`, explicitly excluding mainland-China direct providers. If the strict ZDR route is unavailable, the request fails closed rather than falling back to non-ZDR providers. Data is processed ephemerally in memory, returned directly to your browser, and discarded immediately—**never stored on PortalBridge servers and never used to train AI models**.
* **Strict Local Mode (100% Offline Document Processing):** Agencies with strict offline compliance requirements can toggle **Strict Local Mode** ON in **Settings** (or choose **Keep Local Only** on any extraction consent dialog). When enabled, PortalBridge blocks all cloud PDF extraction calls so 100% of document parsing remains strictly on your local computer with zero document bytes transmitted.
* **Optional "Use Your Own AI Key" (BYOK — Off by Default):** If you optionally turn on **Use Your Own AI Key** in **Settings** and enter your own API key (or private server link), scanned PDF pages are sent **directly from your browser to your chosen provider** under your own account. Your key is encrypted locally on your device via WebCrypto AES-256-GCM; PortalBridge servers never see your key or those pages.
* **Live Privacy Proof Receipt:** Open **Settings → Privacy Proof** at any time to inspect outbound requests, blank box labels mapped, consented ZDR pages processed, option-match metadata counts, and raw JSON request logs.
* **Zero Personal Account Tracking:** PortalBridge does **not** require email signup, user accounts, passwords, IP logging, or location tracking.
* **Anonymous License Verification & Shared Blank-Form Blueprints:** When activating an agency license key, matching unfamiliar empty portal layouts, or using **Fix It (AI)** / **Fix a Missed Box** / **Undo**, PortalBridge communicates with its Supabase Edge Functions strictly to:
  1. Verify cryptographic Ed25519 license keys against server UTC time and a device-bound non-exportable WebCrypto P-256 public key (`pb_licenses` / `pb_license_devices`), plus optional one-way SHA-256 hashed workspace identifiers (never raw URLs, agency PII, or client names) to prevent license abuse. Verified licenses support a 72-hour signed offline grace window during transient network outages.
  2. Supply static insurance form layout rules, compile and cache **PII-redacted blank portal form labels, normalized concept keys, and attributes** (`portal_blueprints_cache` and local `chrome.storage.local` — strictly empty box labels and static UI options, never client input values or dynamic client lists), record anonymized field-mapping quality feedback (`global_field_votes` / `global_mapping_telemetry`), and optionally record a 32-byte SHA-256 verification stamp of local quality-check summaries (`notarize-eo-proof`) without transmitting any PDF or client content.
* **Optional Public Carrier Lookup:** Only when explicitly clicked by the user, PortalBridge looks up public USDOT/MC carrier safety snapshots from the public FMCSA registry (`safer.fmcsa.dot.gov`) using solely the public USDOT/MC number.
* **No Ads or Behavioral Trackers:** PortalBridge contains zero advertising SDKs, third-party analytics, or browsing trackers.

---

## 3. Data Custody & Compliance Alignment
PortalBridge Autofill is built to support insurance agency data-protection obligations:
* **Gramm-Leach-Bliley Act (GLBA):** Agencies retain local encrypted custody of saved client records on their own device; **Strict Local Mode** supports 100% local-only document parsing; consented Cloud ZDR AI enforces stateless encrypted zero-retention processing with no server storage and no AI model training.
* **HIPAA & State Privacy Laws:** Active client sessions and saved profiles remain isolated inside the user's local browser storage, with no persistent server-side policyholder database.
* **Zero Server Storage of Client Files:** Zero customer PDFs, client profiles, or policyholder records are stored on PortalBridge servers.

---

## 4. Permissions & Content Security Policy Disclosure (Manifest V3)
PortalBridge requests only the minimum permissions required for its single purpose:
* **`sidePanel`:** Displays the side-by-side workspace where agents drop files, copy open pages, review extracted details, click **1-Click Paste**, and use **Fix a Missed Box** without covering the carrier portal.
* **`tabs`:** Used locally inside your browser to identify the active carrier or agency portal tab and skip internal browser pages (`chrome://`). Zero browsing history or query parameters are passively collected or tracked.
* **`activeTab` & `scripting`:** Injects form-reading, **Fix a Missed Box** targeting, and autofill helpers into the active tab and its embedded frames strictly when initiated by the user.
* **`storage`:** Stores your local license session token, offline grace verification state, random anonymous `device_id`, UI preferences (theme, Strict Local Mode, box lock, quick bar visibility, optional encrypted local AI key), cached blank-form layouts and generic concept keys, saved **Fix a Missed Box** rules, and optional encrypted user-saved clients strictly on your device (`chrome.storage.local`, `chrome.storage.session`, and local `IndexedDB`).
* **`alarms`:** Schedules automatic local cleanup (such as the 30-minute idle client memory wipe) so temporary client details are cleared automatically if you step away.
* **`host_permissions: ["<all_urls>"]`:** Required because independent agencies quote across hundreds of distinct carrier, MGA, and AMS portal domains. Used strictly to display the optional On-Page Quick Bar and run user-triggered **Copy Page**, **1-Click Paste**, and **Fix a Missed Box** actions across the active portal tab (plus optional public FMCSA USDOT lookups).
* **Extension Pages CSP (`'wasm-unsafe-eval'`):** PortalBridge's `content_security_policy.extension_pages` sets `script-src 'self' 'wasm-unsafe-eval'; object-src 'self';` strictly to allow Mozilla PDF.js's bundled local WebAssembly decoders (`openjpeg.wasm`, `jbig2.wasm`, `qcms_bg.wasm`) to decode JPEG2000/JBIG2/ICC streams offline inside extension pages. PortalBridge never uses `eval()`, `new Function()`, or remotely hosted code.

---

## 5. Contact & Inquiries
If you have questions regarding this privacy disclosure, please contact:
* **Support & Issues:** [https://github.com/sjinsuretech/Portal-Bridge/issues](https://github.com/sjinsuretech/Portal-Bridge/issues)
* **Live Privacy Policy URL:** [https://github.com/sjinsuretech/Portal-Bridge/blob/main/PRIVACY.md](https://github.com/sjinsuretech/Portal-Bridge/blob/main/PRIVACY.md)
