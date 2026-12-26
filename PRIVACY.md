# Privacy Policy & Data Protection Disclosure

**Extension Name:** PortalBridge Autofill  
**Version:** 3.3.1  
**Effective Date:** November 2026  
**Last Updated:** December 27, 2026  

---

## 1. Single Purpose Declaration
PortalBridge Autofill is an insurance agency productivity extension. Its sole purpose is to help licensed insurance agents and agency staff read client insurance documents and records (insurance application PDFs, policy declarations, Excel/CSV schedules, loss history reports, pasted renewal emails/notes, and open agency screens) and fill matching boxes in insurance carrier quote portals, agency management systems, and blank fillable PDFs inside the user's active browser window.

---

## 2. Privacy-First Data Handling & Zero-Client-Data Form Mapping
* **Local-First by Default:** Initial PDF text/form-field reading, Excel/CSV schedule parsing, email/note extraction, bundled local matching (`Model2Vec` inside the browser), quality and safety checks (such as VIN check-digit validation, unit-sanity checks, footer/marketing isolation, and watercraft-vs.-auto separation), open-screen copying, and form autofill run locally on your computer inside browser memory. Active client data stays temporary in memory with one-click clearing (**Clear**) and automatic inactivity wipe after 30 minutes. If you explicitly choose to save a client (**Saved**) or save portal fixes (**Fix a Missed Box**), those records are stored **only locally on your computer** (`IndexedDB` / `chrome.storage.local`) and can be deleted anytime.
* **Ask-First PDF Reader (Zero-Data-Retention):** No PDF text or page image ever leaves your browser without your explicit consent (the consent gate fails closed if dismissed or unavailable).
  * **Digital / Fillable PDFs (`Read PDF Safely with AI`):** For full extraction accuracy on tables, operations, and coverages, PortalBridge asks your permission first and—only after you approve—sends **extracted text only (no page images)**.
  * **Scanned Picture-Only PDFs (`Read Scanned PDF Safely`):** When your browser cannot read a picture scan on its own, PortalBridge asks your permission first and—only after you approve—sends rendered page images.
  * In both modes, payloads are sent over encrypted HTTPS to our stateless extraction endpoint (`extract-pdf-vision`), which routes strictly through US/EU Zero-Data-Retention (ZDR) endpoints configured with zero storage, no AI training, and explicit exclusion of mainland-China direct providers (`zdr: true`, `data_collection: "deny"`, `require_parameters: true`, and `ignore` exclusions). If the strict ZDR route is unavailable, the request fails closed rather than falling back to non-ZDR providers. Text, images, and extracted results are processed in memory, returned directly to your browser, and discarded immediately—never stored on PortalBridge servers or used to train AI models.
* **Optional "Use Your Own AI Key" (Off by Default):** If you optionally turn on **Use Your Own AI Key** in **Settings** and enter your own API key (or private server link), scanned PDF pages are sent **directly from your browser to your chosen provider** under your own account. Your key is stored encrypted locally on your device only; PortalBridge servers never see your key or those scanned pages.
* **Zero Client Information Sent for Form Mapping & Live Privacy Proof:** When using **Copy Page**, **1-Click Paste**, **Fix a Missed Box**, or **Fix It (AI)**, **zero policyholder names, FEINs/Tax IDs, VINs, addresses, phone numbers, emails, payrolls, revenue figures, driver records, or loss histories** leave your computer. Only blank form box labels, control types, compact blank page outlines, extracted non-PII fact labels/types (never values), and structural shape tokens (`[EMPTY]`/`[FILLED]`) are used to match unfamiliar portal layouts through our Zero-Data-Retention mapping & decision service (`zdr: true`, `data_collection: "deny"`, `require_parameters: true`, with mainland-China direct providers excluded). You can inspect **Settings → 100% Private & Safe (Privacy Proof)** at any time to verify `Client details sent: 0` and view the exact blank-label request.
* **Zero Personal Account Tracking:** PortalBridge does **not** require email signup, user accounts, passwords, IP logging, or location tracking.
* **Anonymous License Verification, Shared Blank-Form Blueprints & Field-Fix Feedback:** When activating an agency license key, matching unfamiliar empty portal layouts, or using **Fix a Missed Box**, **More options & fields → Fix It (AI)**, or **Undo**, PortalBridge communicates with its Supabase Edge Functions strictly to:
  1. Verify cryptographic Ed25519 license keys against server UTC time and a device-bound non-exportable WebCrypto P-256 public key (`pb_licenses` / `pb_license_devices`), plus optional one-way hashed workspace identifiers (never raw URLs, agency PII, or client names) to prevent license abuse.
  2. Supply static insurance form layout rules, compile and cache **PII-redacted blank portal form labels, normalized concept keys, and attributes** (`portal_blueprints_cache` and local `chrome.storage.local` — strictly empty box labels, generic concept names like `wiringyear`, and static UI options, never client input values or dynamic client lists), record anonymized **Fix a Missed Box** and field-mapping quality feedback (`global_field_votes` / `global_mapping_telemetry`), and optionally record a 32-byte SHA-256 verification stamp of local quality-check summaries (`notarize-eo-proof`) without transmitting any PDF or client content.
* **Optional Public Carrier Lookup:** Only when explicitly clicked by the user, PortalBridge looks up public USDOT/MC carrier safety snapshots from the public FMCSA registry (`safer.fmcsa.dot.gov`) using solely the public USDOT/MC number.
* **No Ads or Behavioral Trackers:** PortalBridge contains zero advertising SDKs, third-party analytics, or browsing trackers.

---

## 3. Data Custody & Compliance Alignment
PortalBridge Autofill is built to support insurance agency data-protection obligations:
* **Gramm-Leach-Bliley Act (GLBA):** Agencies retain local custody of saved client records and saved portal fixes on their own device; form mapping transmits zero Non-Public Personal Information (NPI); opt-in AI PDF reading (extracted text only for digital PDFs or rendered pages for scanned PDFs) uses stateless, fail-closed Zero-Data-Retention processing with zero server storage.
* **HIPAA & State Privacy Laws:** Active client sessions and saved profiles remain isolated inside the user's local browser storage, with no persistent server-side policyholder database.
* **Zero Server Storage of Client Files:** Zero customer PDFs, client profiles, or policyholder records are stored on PortalBridge servers.

---

## 4. Permissions Disclosure (Manifest V3)
PortalBridge requests only the minimum permissions required for its single purpose:
* **`sidePanel`:** Displays the side-by-side workspace where agents drop files, copy open pages, review extracted details, click **1-Click Paste**, and use **Fix a Missed Box** without covering the carrier portal.
* **`tabs`:** Used locally inside your browser to identify the active carrier or agency portal tab and skip internal browser pages (`chrome://`). Zero browsing history is logged or sent.
* **`activeTab` & `scripting`:** Injects form-reading, **Fix a Missed Box** targeting, and autofill helpers into the active tab and its embedded frames strictly when initiated by the user.
* **`storage`:** Stores your local license session token, random anonymous `device_id`, UI preferences (theme, box lock, quick bar visibility, optional encrypted local AI key, optional PDF reader consent preference), cached blank-form layouts and generic concept keys, saved **Fix a Missed Box** rules, and optional user-saved clients strictly on your device (`chrome.storage.local` and local `IndexedDB`).
* **`alarms`:** Schedules automatic local cleanup (such as the 30-minute idle client memory wipe) so temporary client details are cleared automatically if you step away.
* **`host_permissions: ["<all_urls>"]`:** Required because independent agencies quote across hundreds of distinct carrier, MGA, and AMS portal domains. Used strictly to display the optional On-Page Quick Bar and run user-triggered **Copy Page**, **1-Click Paste**, and **Fix a Missed Box** actions across the active portal tab (plus optional public FMCSA USDOT lookups).

---

## 5. Contact & Inquiries
If you have questions regarding this privacy disclosure, please contact:
* **Support & Issues:** [https://github.com/sjinsuretech/Portal-Bridge/issues](https://github.com/sjinsuretech/Portal-Bridge/issues)
* **Live Privacy Policy URL:** [https://github.com/sjinsuretech/Portal-Bridge/blob/main/PRIVACY.md](https://github.com/sjinsuretech/Portal-Bridge/blob/main/PRIVACY.md)
