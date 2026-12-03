=== MegaGovern ===
Contributors: megagovernpro
Tags: ai-transparency, compliance, disclosure, governance, ai-labels
Requires at least: 6.0
Tested up to: 6.7.2
Stable tag: 2.0.0
Requires PHP: 7.4
License: GPL-2.0-or-later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Document, disclose, and verify AI usage across your WordPress website with a privacy-first transparency workflow.

== Description ==

MegaGovern is a **Local-First WordPress toolkit** that helps website owners **disclose, document, and verify how artificial intelligence is used across their content**, while maintaining privacy and avoiding claims of guaranteed legal compliance.

### Core Workflow

**Declare → Disclose → Verify → Preserve Evidence**

### The MegaGovern Difference

> **Disclosure ≠ Evidence**

| Layer | Audience | Purpose |
|-------|----------|---------|
| **Disclosure** | Visitors | Labels, badges, verification pages |
| **Evidence** | Organizations | Snapshots, hashes, audit trails, evidence bundles |

### Why MegaGovern?

- **True Local-First** — No cloud scanning, no external AI APIs, no data uploaded.
- **Transparency Always Accessible** — 100% Free & Open with full disclosure, evidence, and agency features included.
- **Support Transparency, Not Legal Guarantees** — Documentation tool, not compliance guarantee.
- **Trust Over Manipulation** — No fear marketing, no dark patterns, no license key lockouts.

### Core Features (All Included)

#### Disclosure Layer

- AI declaration for posts, pages, products, and custom post types
- 5 transparency label styles (EU Icon, Pill, Minimal, Banner, Outline)
- AI.txt generator (16-section machine-readable format)
- LLMs.txt generator with Priority Signals
- Robots.txt generator (3-tier crawler policy)
- Hash-protected Verification page (`/ai-transparency-{hash}`)
- Trust badge shortcode (`[megagovern_badge]`) and label shortcode (`[megagovern_label]`)
- Floating transparency notice drawer
- Global regulatory alerts (EU AI Act, US, China, and international)
- Multi-language support (12 languages including Arabic, German, Spanish, French, Italian, Dutch, Portuguese, Romanian, Swedish, Turkish, Chinese, and English)
- 365-day evidence retention

#### Evidence & Governance Layer

- Printable & PDF-ready compliance reports and CSV exports
- Content snapshots captured at declaration time
- Media provenance capture (EXIF/IPTC/C2PA presence detection)
- Structured evidence bundles (ZIP with cryptographic checksums)
- Custom label text & custom notice colors
- Editable AI policy page (`/ai-policy`)
- Multi-site management & agency hub
- White label (custom branding and client presentation)
- Advanced governance score breakdown

### The Product Principles

| # | Principle | Description |
|---|-----------|-------------|
| 1 | **Transparency Is Always Accessible** | Full transparency toolkit available free and open |
| 2 | **True Local-First Architecture** | No cloud, no AI APIs, no data uploaded |
| 3 | **Disclosure ≠ Evidence** | Visitor-facing vs. organizational documentation |
| 4 | **Support Transparency, Not Legal Guarantees** | Documentation tool, not compliance guarantee |
| 5 | **Trust Over Manipulation** | No fear marketing, no license keys, no dark patterns |

### Target Users

- **Website Owners** — Simple AI transparency management
- **Agencies** — Standardized AI disclosure workflows for client websites
- **Publishers** — Documentation of AI-assisted content
- **Ecommerce Businesses** — Transparency around AI-generated product descriptions, images, and marketing content
- **Organizations** — Internal AI governance documentation

== Installation ==

1. Upload the `megagovern` folder to the `/wp-content/plugins/` directory, or install through the WordPress Plugins screen.
2. Activate the plugin through the 'Plugins' menu in WordPress.
3. Complete the Setup Wizard or go to **MegaGovern → Settings** to configure your jurisdiction and preferences.
4. Start declaring content from the **Transparency Center**.

== Frequently Asked Questions ==

= Does MegaGovern detect AI-generated content? =

No. MegaGovern is a transparency documentation toolkit, not an AI detector. It helps you disclose and document AI usage manually.

= Does MegaGovern guarantee legal compliance? =

No. MegaGovern supports transparency practices and documentation workflows but does not provide legal advice or guarantee compliance.

= Is my data sent to external servers? =

No. MegaGovern is Local-First. All content processing and storage happens inside your WordPress website.

= What does the evidence bundle include? =

The structured evidence bundle includes:
- `MANIFEST_README.txt` with legal disclaimer
- `TRUST_REPORT.txt` and `Framework_Metrics.csv`
- `Governance_Timeline.csv` audit trail
- `ai.txt` and AI usage policy
- `Database_Hashes.json` integrity proof
- Content snapshots captured at declaration time
- Media provenance metadata records

= Are all features unlocked in MegaGovern 2.0.0? =

Yes. Starting with version 2.0.0, MegaGovern includes the complete disclosure, evidence, reporting, and agency toolkit locally with no license key gates or feature locks.

= How many languages are supported? =

MegaGovern supports 12 languages: English, Arabic, German, Spanish, French, Italian, Dutch, Portuguese (Brazil), Romanian, Swedish, Turkish, and Chinese (Simplified).

= Where can I find documentation? =

Full documentation is available at: https://megagovern.com/docs

== Screenshots ==

1. Dashboard — Mission Control
2. Transparency Center — Content Hub
3. Regulatory Alerts
4. Reports & Evidence
5. Platform Settings
6. AI Transparency Notice
7. Evidence Bundle (365-day retention)
8. Agency Hub

== Changelog ==

= 2.0.0 =
* Unified MegaGovern 2.0.0 release combining full disclosure, evidence, reporting, and agency governance tools
* Added Content Snapshots, Media Provenance (EXIF/IPTC/C2PA presence), and Structured Evidence Bundle ZIP export
* Added AI.txt, LLMs.txt, and 3-tier Robots.txt generators
* Added hash-protected public Verification Page and customizable AI Transparency Notice drawer
* Added Legacy Archive exemption management, Regulatory Alerts across 15+ jurisdictions, and Agency Hub
* Added 12-language translation packs and RTL support
* Improved database schema, upgrade migrations, security hardening, and PHP 7.4–8.x compatibility

= 1.0.8 =
* WordPress.org compliance and security improvements
* Updated uninstall cleanup and transparency center templates

= 1.0.1 =
* Initial free version release with AI content declaration, transparency labels, and content registry

== Upgrade Notice ==

= 2.0.0 =
MegaGovern 2.0.0 brings the complete local-first AI transparency, evidence bundle, and governance toolkit. Database tables upgrade automatically on update.

== License ==

This plugin is licensed under the GPL-2.0-or-later.

== Privacy ==

MegaGovern is Local-First. No content or personal data is sent to external servers.

Data stored locally:
- Content declarations (`postmeta`)
- Audit logs (`mega_declaration_log`, `megagovern_evidence_logs`)
- Content snapshots (`mega_content_snapshots`)
- Media provenance records (`postmeta`)

External data:
- 100% Local-First: Zero external services, telemetry, or remote API calls required.
- No external license validation servers or tracking.

For more details, see the Privacy Policy at: https://megagovern.com/privacy

== Credits ==

- Plugin: https://megagovern.com
- Support: https://megagovern.com/support
- Documentation: https://megagovern.com/docs
- GitHub: https://github.com/megagovern/

== Translation Credits ==

- Arabic (العربية)
- German (Deutsch)
- Spanish (Español)
- French (Français)
- Italian (Italiano)
- Dutch (Nederlands)
- Portuguese (Português do Brasil)
- Romanian (Română)
- Swedish (Svenska)
- Turkish (Türkçe)
- Chinese (简体中文)
