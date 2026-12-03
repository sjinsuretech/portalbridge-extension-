# Privacy Policy & Data Protection Disclosure

**Extension Name:** PortalBridge Autofill  
**Version:** 2.3.0  
**Effective Date:** November 2026  
**Last Updated:** December 3, 2026  

---

## 1. Single Purpose Declaration
PortalBridge Autofill is an insurance agency productivity extension. Its sole purpose is to allow licensed insurance agents and customer service representatives (CSRs) to parse insurance applications and client records (ACORD PDFs, Excel/CSV schedules, Loss Runs, pasted renewal emails/notes, and live AMS screens) locally in browser memory and populate matching fields into insurance carrier rating portals, agency management systems, and fillable AcroForm PDFs within the user's active browser window.

---

## 2. Zero Policyholder Data Egress Guarantee
* **Client Documents & Vault Stay Strictly on Your Device:** All PDF reading, XFA/AcroForm filling, Excel/CSV parsing, email/note extraction, E&O audits, and policyholder form population execute exclusively inside your browser (`ArrayBuffer` in RAM). Active session records remain in RAM with 1-click clearing (`Clear`) and automatic inactivity wipe. If you explicitly choose to save a client for reuse (**Saved Clients**), or save domain defaults / selector links (**Saved Links**), those records are stored **only locally on your device in browser `IndexedDB`** (`PortalBridgeTeachDB`) and can be deleted anytime. **Zero PDF files, insured names, FEINs, VINs, addresses, or loss histories are transmitted to or stored on any external server.**
* **Zero Personal Account Data & Live Privacy Receipt:** PortalBridge does **not** require email signup, user profiles, passwords, IP logging, or geolocation tracking. Users can inspect the **Live Privacy Receipt** at any time via **Settings (`⚙️`) → 100% Local & Private** (`Values sent: 0 | Client bytes sent: 0`).
* **Stateless Mapping & Anonymous Cryptographic Seat Licensing:** When activating a license or resolving unmapped carrier form labels, PortalBridge communicates with its Supabase Edge Functions strictly to:
  1. Verify cryptographic Ed25519 license keys against server UTC time and a hardware/browser-bound non-exportable WebCrypto ECDSA P-256 public key (`pb_licenses` / `pb_license_devices`), plus optional one-way SHA-256 hashed AMS workspace identifiers (never raw URLs, agency PII, or client names) for anonymous abuse-prevention telemetry.
  2. Supply static ACORD schema rules, map **empty carrier portal form labels/attributes** (never field values or policyholder data) statelessly in server RAM, and optionally notarize a 32-byte SHA-256 hash of local E&O Proof summaries (`notarize-eo-proof`) without transmitting PDF contents.
* **Opt-In Public Registry Enrichment:** Only when explicitly clicked by the user, PortalBridge queries public USDOT/MC carrier safety snapshots from the FMCSA registry (`safer.fmcsa.dot.gov`) using solely the public USDOT/MC identifier.
* **No Third-Party Analytics, Ads, or Cloud LLM Sharing:** PortalBridge contains no advertising SDKs, cloud LLM uploads, analytics trackers, or behavioral telemetry.

---

## 3. Regulatory Compliance
PortalBridge Autofill is engineered for insurance agency compliance:
* **Gramm-Leach-Bliley Act (GLBA):** Policyholder Non-Public Personal Information (NPI) never leaves the agent's local browser; agencies retain full local custody of all client files and records.
* **HIPAA & State Privacy Acts:** Any sensitive commercial or personal application details remain isolated inside the user's local browser session/storage.
* **Zero Server Retention:** Zero customer documents or policyholder records are stored on developer infrastructure.

---

## 4. Permissions Disclosure & Usage
PortalBridge requests only the minimum Manifest V3 permissions required:
* **`sidePanel`:** Displays the persistent side-by-side workspace where agents load files, review extracted schedules, jump to empty required fields, and monitor autofill progress without covering the carrier portal.
* **`tabs`:** Used strictly locally in the browser to locate the active carrier or AMS portal tab across windows and distinguish internal browser pages (`chrome://`). Zero browsing history or URLs are logged or transmitted.
* **`activeTab` & `scripting`:** Injects deterministic DOM value setters and main-world framework helpers into form controls and embedded rating frames on the active tab when explicitly initiated by the user.
* **`storage`:** Stores the local license session key, anonymous random `device_id`, UI preferences (Obsidian/Daylight theme, field-lock state, and On-Page Quick Bar visibility), and local non-PII settings strictly inside `chrome.storage.local` (alongside on-device `IndexedDB` for user-saved `Saved Clients` and `Saved Links`).
* **`host_permissions: ["<all_urls>"]`:** Required so the extension can display its optional On-Page Quick Bar and perform user-triggered reading/autofill across hundreds of carrier, MGA, and agency management system domains (and optional public FMCSA USDOT lookups).

---

## 5. Contact & Inquiries
If you have questions regarding this privacy disclosure, please contact:
* **Repository & Support Issues:** [https://github.com/sjinsuretech/Portal-Bridge/issues](https://github.com/sjinsuretech/Portal-Bridge/issues)
* **Source & Privacy Policy URL:** [https://github.com/sjinsuretech/Portal-Bridge/blob/main/PRIVACY.md](https://github.com/sjinsuretech/Portal-Bridge/blob/main/PRIVACY.md)
