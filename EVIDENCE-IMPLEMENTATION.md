# Website evidence improvements

Implemented on `codex/evidence-based-selected-work`, based on merged main (`805b477`).

## Audit and implementation

- Seven existing cases contain usable descriptions of activities and outputs. Revised their titles and summaries around recognisable situations; retained existing routes, dates, tags, illustrations and contribution details. Separated situation, contribution, outputs and practical significance. Roadmaps and architecture directions are described as planning/design work rather than completed migrations or proven commercial results.
- The existing three featured cases already cover integration architecture, platform/product direction and governance. Kept the selection and moved it immediately after the three engagement models. Reduced five overlapping problem descriptions to two complementary situations. Kept the headline and all three engagement models.
- Removed the case-card excerpt clamp so readers can see the complete summary.
- About now connects senior involvement to documented architecture reviews, stakeholder workshops and interface responsibilities, with a case link.
- Speaking initially linked to two older organiser-published presentations. A subsequent user-supplied set of verified 2026 references replaces that section with three recorded conference talks (Munich, India and Stockholm), additional Berlin and Paris talks, and compact Helsinki, India and Paris workshop/facilitation entries. The repeated India/Berlin talk retains the same title. Conference organisation is explicitly labelled for Helsinki; Paris facilitation is separate from its opening talk. No recording or slides link is offered without a supplied reference.
- No client artefacts were added. Available images are illustrations, editorial diagrams, promotional material and speaker photographs; none establishes a publication-approved client deliverable. The Amadeus canvas is editorial material relating to published research, not evidence of an Osaango client assignment. The existing book preview is general method material.

## Files and evidence map

| File | Existing evidence used |
| --- | --- |
| `src/content/work/ai-assisted-legacy-integration-modernisation.md` | Incomplete documentation; AI-assisted discovery; dependencies, flows and ownership; renewal roadmap |
| `src/content/work/integration-architecture-design-for-strategic-transformation.md` | Current-state review, domain boundaries and patterns; workshops with service owners, architects and vendors; target architecture direction |
| `src/content/work/platform-product-vision-for-ai-enabled-services.md` | Customer/partner needs; product, API and operating-model decisions; sequenced capability roadmap |
| `src/content/work/api-governance-transformation-for-scalable-growth.md` | Governance assessment; ownership/lifecycle expectations; co-created design, documentation and review practices |
| `src/content/work/establishing-api-management-best-practices.md` | Australian financial services context; governance assessment; facilitated roles and decisions; lightweight practices and APIOps review flow |
| `src/content/work/information-architecture-audit-for-global-chemical-manufacturing-company.md` | Manufacturing/UK and Ireland context; architecture review; vendor workshops; future-state architecture |
| `src/content/work/driving-us-market-expansion-an-integration-strategy-case-study.md` | Market/customer research, target solution, operating and business models, roadmap and resources; existing segment/competitor counts and 40 suggestions retained |
| `src/pages/work.astro` | Shortened introduction naming the actual assignment types and outputs |
| `src/pages/index.astro` | Earlier existing work cards; shorter problem section; output-focused featured-work introduction |
| `src/pages/about.astro` | Concrete working relationship and link to integration architecture case |
| `src/pages/speaking.astro` | Selected 2026 appearances using the user-verified recording, programme, archive, workshop and slide links |
| `src/components/PortfolioPreview.astro` | Full summaries without truncation; existing layout retained |

All case evidence above comes from the pre-change Markdown in this repository. It is not independent validation of the original project record. No new client identities, testimonials, project artefacts or metrics were introduced. The US case's existing figures would benefit from a retained source record before being used more widely.

## Before and after examples

- “Integration Architecture Design for Strategic Transformation” → “Making integration decisions across partners, platforms and legacy systems”. The output is now a target architecture direction, domain boundaries, integration patterns and clearer responsibilities, rather than a broad assertion about scalability and faster adaptation.
- “Platform Product Vision for AI-Enabled Services” → “Setting platform priorities around customer and partner integration needs”. The roadmap and prioritisation work are explicit; AI opportunities are distinguished from deployed solutions.
- “API & Governance Transformation for Scalable Growth” → “Agreeing API ownership and review practices across teams”. The summary names ownership, lifecycle, design, documentation and review work.
- US expansion: replaced “future-proof” and accelerated-growth language with the documented integration strategy, operating model, product roadmap and resource priorities.

## Speaking sources

Current section uses the verified 2026 references supplied by the user. All three YouTube URLs, their remotely hosted thumbnails and the Helsinki PDF returned HTTP 200. Thumbnails also loaded successfully in the browser; media was not downloaded or rehosted. Speaker Deck, Berlin, Paris, Helsinki archive and ConfEngine pages were inspected with the web research tool. Berlin's text extraction confirms the 2026 event but does not expose the individual session; the specific talk attribution uses the user's verified record. Desktop/mobile previews confirmed the three-column recording layout stacks at narrow widths without horizontal overflow. Build and built-page recording/section checks pass.

Earlier audit references, retained here for provenance (replaced on the published page to keep the selection concise):

- [apidays Helsinki & North 2025, organiser-published slides](https://speakerdeck.com/apidays/apidays-helsinki-and-north-2025-from-chaos-to-clarity-designing-ai-ready-apis-with-apiops-cycles-marjukka-niinioja-osaango): speaker, event/year and session title. Verified against the event description, rather than reused Paris footers inside the slides.
- [apidays Helsinki & North 2023, organiser-published slides](https://speakerdeck.com/apidays/apidays-helsinki-and-north-2023-business-oriented-api-products-with-apiops-cycles-marjukka-niinioja-osaango): speaker, event/year and session title, confirmed in the indexed organiser presentation description/transcript. Direct retrieval via the research tool failed, so future link availability should be monitored.

## Evidence to obtain manually

1. A publication-approved, anonymised integration architecture/dependency diagram, with its client question, Osaango's authorship/contribution and the decision or planning stage it supported. Remove system, organisation and personal identifiers.
2. A redacted API assessment or responsibility-model excerpt showing actual findings, priorities and agreed owners. Identify which recommendations were accepted and which practices were put into use.
3. A real platform capability roadmap or completed training/workshop artefact, with permission, context and a short explanation of what participants decided or applied afterward.

Also obtain the correct approved account for the existing Fondia case: its legal-services introduction conflicts with references to agencies and inter-agency work in the body. It remains unchanged. Confirm whether the similarly worded manufacturing and integration architecture cases describe separate assignments before adding more detail. Obtain evidence of realised outcomes before strengthening those claims. The speaking evidence gap has now been addressed by the supplied 2026 references.

## Verification

- `npm run build`: passed after final content corrections; Astro emitted an unused-import warning from dependency code.
- `git diff --check`: passed after removing trailing whitespace.
- Built all 36 existing HTML pages. Audited 972 root-relative links and their anchors; no new broken destinations. Two existing missing destinations remain: the Books page's old APIOps event URL and an Amadeus article's `.json` asset link. Historical content was left outside this change.
- Verified all four evidence headings and matching source titles across the seven revised case pages. Listings and featured cards use the same content collection as detail pages.
- Reviewed Homepage, Work and Speaking in desktop and mobile browser previews. Narrow-viewport checks on Homepage and Work showed no horizontal content overflow. Existing responsive grids, typography and visual identity retained.
- No lint or dedicated type-check command is configured; `@astrojs/check` is not installed. The build generates Astro types but does not replace a full type-check.
- How We Help and the three engagement-model names were inspected and retained. No framework, dependency, navigation, contact mechanism or APIOps role changes.
