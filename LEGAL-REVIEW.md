# Legal review checklist: Terms, Privacy Policy, Refund Policy (version 2)

For the reviewing lawyer and the Direktur, before version 2 goes to production. Content owner: konfersi-team (business). Tracking: platform/konfersi-universe#258 (parent #9; decisions delegated in #15).

**What changed in version 2:** the refund rules in Terms §12.2–12.3 and the matching refund page (decided in #258). The Privacy Policy is unchanged apart from the version note. It is listed here because the decision on #258 asks for it to be reviewed together with the other two. Since then the Privacy Policy draft has gained the public profile clauses (`privacy-public-profile`) and, for platform/konfersi-universe#289, account deletion and purge, the account data export and AI CV import (`privacy-purge-export-cv-import`, see below).

**Pages:**

| Page | English | Indonesian (prevails) |
|---|---|---|
| Terms of Service | `docs/en/legal/terms.md` | `docs/id/legal/terms.md` |
| Privacy Policy | `docs/en/legal/privacy.md` | `docs/id/legal/privacy.md` |
| Refunds & cancellation (practical guide) | `docs/en/billing/refunds-and-cancellation.md` | `docs/id/billing/refunds-and-cancellation.md` |

Open items on each page are listed in its `review:` frontmatter. The id `lawyer-review-v2` stands for this checklist.

## Decisions to confirm (from #258)

- [ ] **Data controller:** PT Konfersi Metocean Climate Consultant (NIB 2009240105369). Confirm the company details in Privacy §1.1 and §15.
- [ ] **Processors:** Cloudflare (hosting, D1, R2, transactional email via Cloudflare Email Sending, network security), Midtrans (payments), Authentik and its host (staff sign-in), and Frappe Helpdesk (support tickets). Confirm the list is complete and that a data processing agreement or equivalent terms exist with each (UU PDP art. 51).
- [ ] **Course refunds:** a full refund until 7 days before the first live session, or before 20% of self-paced content has been consumed. Confirm that "consumed" measured by recorded lesson progress is acceptable evidence.
- [ ] **Lab plans/add-ons:** non-refundable once any quota is used, with pro-rated refunds only for service failure. Confirm this is consistent with UU 8/1999 (Consumer Protection), and confirm the effect of §12.6 (consumer rights not waivable).

## Points for the lawyer

- [ ] **Terms §12.2(b), default, confirm:** a self-paced course is refundable within **14 days of purchase**, and only while less than 20% of it has been consumed.
- [ ] **Terms §12.3, default, confirm:** a plan or add-on is refundable within **7 days of purchase** if none of its quota has been used.
- [ ] **Private Course:** follows its own written terms. Confirm that's sufficient.
- [ ] **Bilingual clause:** the Indonesian version prevails (UU 24/2009 on language). Confirm both versions say the same.
- [ ] **Changes clause:** at least 14 days' notice for material changes (Terms §20, Privacy §14). Confirm the notice method (email plus an in-app banner).
- [ ] **Cross-border transfers** (Privacy §5, UU PDP art. 56): team members in Japan and Cloudflare's global network. Confirm the safeguard or consent basis.
- [ ] **Course payment-orders database processor** (`privacy-course-orders-processor`, still open): name the provider before production.
- [ ] **Retention periods** (Privacy §6): 10 years for transaction records under UU 8/1997. Confirm the period is correct.
- [ ] **Breach notification:** 3 × 24 h to subjects and the authority (UU PDP art. 46). Confirm the operational owner.
- [ ] **Account purge, export and AI CV import** (`privacy-purge-export-cv-import`, #289; Privacy §2.9, §3, §4.2, §6, §9.1, §12.4):
  - 30-day grace after an account is deleted, then the hourly purge deletes or anonymises the data per the personal-data map (backend `src/lib/personal-data-map.ts`). Orders, payments, certificates and support requests are retained with a pseudonymous code. Confirm the retention basis for each, in particular certificates (art. 20(2)(c)/(f)), since they stay publicly verifiable.
  - The account-wide export exists in the API but has no button yet, so §9.1 offers it "on request". Confirm that's sufficient for art. 7 and 13.
  - AI CV import: the CV is processed once by Workers AI (Cloudflare) and never stored. A billing record (project, model, tokens, outcome) is kept and de-linked from the person at purge. Confirm the legal basis (contract, (b)) and that Cloudflare's processor terms cover Workers AI.
- [ ] Other open clauses still flagged on the Terms: `terms-6.3-risk-assessment-released`, `terms-scope-mcp-and-io-certificates`.

## Before publishing to production

- [ ] Set the effective date in the version callout on all six pages. Allow at least 14 days' notice for the Terms and Refund changes, then remove the "draft for legal review" callout.
- [ ] Remove `lawyer-review-v2` (and any other resolved ids) from `review:`.
- [ ] Notify existing users of the Terms and Refund change by email or in-app.
- [ ] Confirm the pages are linked from sign-up (Accounts: Terms and Privacy), checkout (Console: Terms and Refund Policy), and the site footer (Landing: Terms, Privacy, Refunds).
- [ ] Promote `stg` to `main` in konfersi-docs. Production serves docs from `main`.

Reviewed by: ____________________  Date: ____________  Approved by (Direktur): ____________________  Date: ____________

---

# Legal review checklist: version 3 (master Terms + service annexes)

For @sekar (legal and business), reviewing on stg after the merge. Structure decided by the Director on 18 Dec 2026: one master Terms of Service, a service annex per Service (A Metocean Data & Mission Planning, B Renewable Tools, C Lab, D Courses), and companion policies (Privacy with a country annex for SG/MY/TH/VN, Acceptable Use, AI & metocean disclaimer, Cookies, Support service levels). The Indonesian text prevails. The pricing, tax, billing-entity and dispute clauses come from the backend draft of 18 Dec 2026 (Pricing v1 decisions).

Each open point is marked in the page text as **[@sekar: …]**, and each law or document cited from memory as **[unverified: …]** / **[belum diverifikasi: …]**. `validate.mjs --release` fails while any marker or `review:` id is left, so nothing here reaches production before it is cleared.

| Review id | Where | Decision needed |
|---|---|---|
| `tos-v3-structure` | Terms 3, all annexes, disclaimer, AUP | Order of precedence (signed agreement > Order Confirmation for price/term > annex for its Service > Terms > policies); renumbered cross-references. Terms 3.2 confirmed by @sekar on 21 Dec 2026 (marker removed); the rest stays open |
| `tos-v3-billing-entity` | Terms 6 | Billing entity and NPWP duties; consequences of false details (invoice the difference, suspend, close); notice period before closure |
| `tos-v3-access` | Terms 7, Annex C 3 | "Access to an online service, no licence of software" wording (service vs royalty classification) |
| `tos-v3-tax` | Terms 13.4–13.8 | Prices exclusive of taxes; gross-up of withholding; 30 days for the withholding slip; reverse charge; tax-treaty certificate; whether any clause differs per country |
| `tos-v3-currency` | Terms 6.2, 13.2 | Currency follows the billing entity's country (IDR in Indonesia incl. branches of foreign companies; USD abroad); check against the Currency Law |
| `tos-v3-payment-providers` | Terms 13.9 | Providers named at checkout instead of in the Terms; add the second provider to the Privacy Policy when live |
| `tos-v3-liability` | Terms 19.2 | Cap of 12 months' fees for the Services concerned; same cap for buyers outside Indonesia |
| `tos-v3-bani` | Terms 27 | BANI arbitration: language (draft: Indonesian; the backend draft proposed English), one arbitrator, seat Jakarta; relation to consumer rights (BPSK) |
| `tos-v3-language` | Terms 28 | Both versions binding, Indonesian prevails; legal basis |
| `tos-v3-citations` | Terms 13.2, 27.2, 28; privacy annex | Confirm every cited law against its official text (citation list below) |
| `tos-v3-regulatory-presets` | Annex B 1 | Regulatory presets are technical aids, not a legal opinion |
| `tos-v3-sla` | Support service levels | 1 business day to first reply; work on a critical defect starts within 3 business days (Director, 18 Dec); definition of critical defect and business day; support hours |
| `privacy-country-annex` | Privacy country annex | Each country's law, rights and transfer basis; the local contact or representative duties, if any |

Confirmed by @sekar on 21 Dec 2026 (through QA): the English wording revisions requested by QA in the Terms (subtitle, 1.1, 2 Customer Data, 3.1, 4.1, 5.1, 5.4, 6.3, 8.1, version date 21 Dec 2026) and in Annex A (draft notice, introduction, 3.1, version date 21 Dec 2026), and the order of precedence in Terms 3.2. Review id `tos-wording-1221` is closed. The Indonesian texts were not changed apart from removing the 3.2 marker.

## Citations checked against official sources (18 Dec 2026)

| Cited in | Law or document | Official source | Status |
|---|---|---|---|
| Terms 28 | UU No. 24 Tahun 2009 tentang Bendera, Bahasa, dan Lambang Negara, serta Lagu Kebangsaan, Pasal 31 (Indonesian required; foreign party: also its language and/or English; no prevailing-language rule) | peraturan.go.id/files/UU+24+Tahun+2009.pdf | Verified |
| Terms 28 | Perpres No. 63 Tahun 2019 tentang Penggunaan Bahasa Indonesia, Pasal 26(4) (on a difference in interpretation, the language agreed in the agreement is used) | peraturan.go.id/files/ps63-2019.pdf | Verified |
| Terms 13.2 | UU No. 7 Tahun 2011 tentang Mata Uang, Pasal 21(1) and 21(2)(c) (international trade transactions exempt) | peraturan.go.id/files/uu7-2011.pdf | Verified; applicability to USD billing is a @sekar point |
| Terms 14.5, 19.3, 27.3 | UU No. 8 Tahun 1999 tentang Perlindungan Konsumen | peraturan.go.id/files/uu8-1999.pdf | Verified |
| Terms 19.3, Privacy 5 | UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi, Pasal 56 | peraturan.go.id (Salinan UU Nomor 27 Tahun 2022) | Verified |
| Terms 27.2 | UU No. 30 Tahun 1999 tentang Arbitrase dan Alternatif Penyelesaian Sengketa | peraturan.go.id/files/uu30-1999.pdf | Verified |
| Terms 27.2 | Badan Arbitrase Nasional Indonesia (BANI); Peraturan dan Prosedur Arbitrase BANI 2025 | baniarbitration.org (the old domain bani-arb.org no longer belongs to BANI: do not link it) | Verified |
| Privacy annex 3.1 | Singapore Personal Data Protection Act 2012, s 26 | sso.agc.gov.sg/Act/PDPA2012 | Verified |
| Privacy annex 3.2 | Malaysia Personal Data Protection Act 2010 [Act 709], amended by Act A1727 (2024); s 129 | pdp.gov.my (reprint as at 15 Sep 2026) | Verified |
| Privacy annex 3.3 | Thailand Personal Data Protection Act B.E. 2562 (2019), s 28 | official sites not reachable; only unofficial translations seen | **Not verified**, marked in the text |
| Privacy annex 3.4 | Vietnam Decree 13/2023/ND-CP; Law on Personal Data Protection No. 91/2025/QH15 (passed 26 Jun 2025, in force 1 Jan 2026) | vanban.chinhphu.vn; sbv.gov.vn | Decree 13 verified; Law confirmed from official government pages, its text not read. Decree 13 ceased on 1 Jan 2026: Decree 356/2025/ND-CP, Article 42 (congbao.chinhphu.vn, Official Gazette no. 18 of 18 Jan 2026), checked 24 Dec 2026 |

## Before version 3 goes to production

- [ ] Clear every marker and `review:` id above.
- [ ] Set the effective date in the callouts (at least 14 days after notice) and remove the "draft" callouts.
- [ ] Notify users (email or in-app) and record the accepted version at sign-up and checkout (Terms 29.3).
- [ ] Release Annex B and Annex C together with Renewable Tools and Lab (remove their `release-scope.json` entries).
