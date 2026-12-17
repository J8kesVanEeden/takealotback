---
title: "CGSO complaint process: service standards & timing (snapshot)"
citation: "cgso.org.za/the-process, retrieved 7 May 2026"
court_or_publisher: "Consumer Goods and Services Ombud (CGSO)"
date: "2026-05-07"
primary_url: "https://www.cgso.org.za/the-process/"
wayback_url_earlier: "https://web.archive.org/web/20260507140055/https://www.cgso.org.za/the-process/"
wayback_url_dated: "https://web.archive.org/web/20261008134137/https://www.cgso.org.za/the-process/"
metaDescription: "CGSO's process page (snapshot): 15 business days for the supplier to respond; 60 business days to resolve under the 2015 Code. Since 1 December 2026 the new Code (GG 55719) sets 60 days from the start of the CGSO's investigation."
retrieved: "2026-11-10"
retrieved_by: "WebFetch on 2026-05-07; Wayback SPN snapshot captured same day."
used_in:
  - "src/data/content.ts — ESCALATION (CGSO entry) timing addition"
  - "src/data/content.ts — CLAUSES[19] (inspection-assessment-delay) — 'CGSO 60-day benchmark' angle"
copyright: "Published by an accredited ombud for public information. Quoted for criticism and review under s 12(1)(b) Copyright Act 98 of 1978."
updated: "2026-12-17"
---

# CGSO complaint process: service standards & timing
## cgso.org.za, retrieved 2026-05-07

## Why the site cites this

The CGSO's published process page sets the timing benchmarks against which the site measures Takealot's responsiveness. Internally: an inspection inside Takealot that takes longer than a whole CGSO complaint cycle is, in our view, hard to defend as reasonable. Externally: a complainant going to the CGSO knows what to expect, and when they can escalate to the NCC.

## Verbatim extracts

### Supplier response: 15 business days

> "they will then contact the supplier to request that they try and resolve the complaint directly with you within the first 15 business days."

### CGSO target overall resolution: 60 business days

> "the CGSO has 60 business days within which to resolve a complaint."

### Escalation to the NCC: CPA s 71

> "you may approach The National Consumer Commission in accordance with section 71 of the Consumer Protection Act alternatively, you may seek legal assistance."

### Industry Code (mentioned, not quoted in detail on the page)

The page references "our industry Code" in connection with the 60-day standard. This is a reference to the **Consumer Goods and Services Industry Code of Conduct**, gazetted under CPA s 82 (March 2015), replaced on 1 December 2026 by the 2026 Code (GG 55719, GN 4264), whose cl 15.2.5.1 sets a target of "60 (sixty) days from commencement of an investigation"; see [cgso-code-2026.md](./cgso-code-2026.md). (Added 2026-11-18; this snapshot of the CGSO page predates the new Code. A copy of the page dated 2026-12-12, read on 2026-12-17, still says "60 business days", which is the 2015 figure.) Compulsory participation under the 2015 Code is the basis of *CGSO NPC v Voltex (Pty) Ltd* [2021] ZAGPPHC 309, already cited on the site.

## Site reliance

- **ESCALATION, CGSO entry:** the 15-day / 60-day numbers are added so that consumers know what to expect.
- **Clause 20 (inspection-assessment-delay), "CGSO 60-day benchmark" angle:** the 60-day published target is a useful comparator.
- **No consumer fee shown:** the page doesn't surface a fee schedule. (The CGSO is funded by the businesses that must take part in its scheme: 2026 Code cl 4.2 requires participants to "contribute towards the funding of the CGSO".)

## How to refresh this snapshot

1. Re-fetch https://www.cgso.org.za/the-process/. (The old path, `/cgso/the-process/`, redirects there with a 301 in every Wayback capture from 7 May 2026 on.)
2. Diff against the verbatim quotations above.
3. If timing standards change, bump `retrieved` and update the cited numbers in `src/data/content.ts` (ESCALATION + Clause 20).
4. Re-trigger `npm run archive -- https://www.cgso.org.za/the-process/` for a fresh Wayback snapshot.
