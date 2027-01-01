Poultry Logs — Normalisation Standard | Logs.Normalisation.v010114

Version: v010114
Owner: José Flor – OzFlor
Effective date: 1 January 2027

1. Purpose

This document defines the instructions for AI-assisted normalisation of my original poultry observations.

The daily raw log is the source material. This standard governs how it is organised, calculated, presented and cross-referenced.

The AI is an organisation, normalisation and analysis assistant. It is not the observer, caretaker, breeder or source of new observations.

2. Required outputs

Produce two separate Markdown documents from each daily raw log:

1. Full Poultry Log — all relevant poultry, individual, environmental, behavioural, feeding, health and caretaker observations.
2. GameSilkies Log — only GameSilkies project-related observations, including relevant environmental and flock context.

Do not duplicate unrelated material in the GameSilkies document.

Use the exact daily identifiers supplied by the template:

- "Poultry.LogDDMMYY"
- "GameSilkies.LogDDMMYY"

The GitHub filenames add ".md".

3. Normalisation rules

- Preserve the original meaning, observations, chronology and uncertainty.
- Do not invent, infer or silently fill missing observations.
- Distinguish direct observations, caretaker interpretations, hypotheses and confirmed information.
- Shorten repetition and move misplaced content under the appropriate heading.
- Retain relevant individual bird histories and identifiers.
- Omit blank or unrecorded measurements. An absent entry does not mean zero.
- Keep the original observation times. Logs begin when the preceding log ends; they are not necessarily fixed 24-hour periods.
- When a house number appears, replace it with "a neighbouring house".
- Use consistent units without spaces, for example "48.16g", "2ml".
- Preserve corrections and make retrospective changes transparent.

Refer to the interpretation standards when necessary:

- "Odysee — Poultry Log Clarifiers" (https://odysee.com/@Fazenda.Mondego:5/Poultry-Log-Clarifiers:7)
- "WordPress — Clarifiers & Interpretation Standards" (https://gamesilkies.wordpress.com/clarifiers-interpretation-standards/)

4. Weight calculations

Weight calculations require particular care.

- Compare measurements using their actual dates and times.

- Morning baseline weights are normally taken before coop opening and before feeding.

- A 24-hour change is valid only when the previous measurement is approximately 24 hours earlier, with the actual interval checked.

- Do not label a 48-hour difference as a 24-hour change.

- If the interval is different, identify the actual interval or omit the daily rate.

- Calculate percentage change using:
  
  "((current weight − previous weight) / previous weight) × 100"

- Preserve the original measured weights.

- If a supplied Δ or percentage conflicts with the measurements, flag the discrepancy and calculate the corrected value only when the correct comparison baseline is available.

- Do not silently replace source figures.

- Weight tracking is relevant to growing, sick and supported birds. Mature birds may have no routine weight entries.

When a measurement cannot be reliably compared, state that the change is undetermined.

5. Eggs, incubation and lineage

Preserve egg IDs, laying dates, marker dates, retrieval times, incubation start dates, observations and hatch outcomes separately.

Do not confuse an egg's marker date with its laying date or the date of a later observation.

Keep different egg sets separate when identifiers overlap.

Preserve the project's own lineage notation and uncertainty. Do not turn an unconfirmed identity or caretaker attribution into established genetic fact.

6. Project philosophy and independence

The following preamble must appear at the beginning of both documents:

«The name Gamefowl does not establish that a bird is used for fighting, that its owner supports cockfighting, or that a breeding project has that purpose.
An organisation may have its own policies or concerns, but those should be assessed against actual activities and evidence, not assumptions attached to a name.»

The preamble is the first premise of the project philosophy. The intervening material provides the evidence and reasoning. The closing motto is its conclusion. Do not separate these into unrelated disclaimers.

Retain the project independence notice where relevant:

«While physically operated within Thailand as a matter of geography, the GameSilkies project is independent and is not a Thai project. Local conditions represent ongoing obstacles to its operation. The initiative belongs to José António Flor de Sousa (OzFlor) and is published under @Fazenda.Mondego.»

GameSilkies is an experimental documentation and breeding project, not a recognised or stabilised breed. Do not describe it as a commercial product or institutional project.

7. Document structure and metadata

Use valid Markdown and YAML front matter.

Each document must have:

- Correct date and identifier.
- Start and end of the recorded period.
- Exact title format from the daily template.
- A concise dominant theme suitable for human and search-engine indexing.
- Relevant headings and individual bird sections.
- Clarifiers and interpretation links.
- Project, archive and provenance references.
- The appropriate stable identifier in its footer.

Do not insert blank lines inside YAML front matter. Close the YAML block with "---" before the document body.

8. Publication and archive links

Include the general archive links in the documents:

Main archive — Odysee
" F azenda Mondego — Poultry Logs and Imagery" (https://odysee.com/@Fazenda.Mondego:5)

GitHub — Poultry Logs
"OzFlor/poultry-logs" (https://github.com/OzFlor/poultry-logs)

GameSilkies project
"GameSilkies — Articles and Index" (https://gamesilkies.wordpress.com)

Website mirror
"OzFlor/gamesilkies-website" (https://github.com/OzFlor/gamesilkies-website)

Historical web archive
"OzFlor/fortunecity-archive" (https://github.com/OzFlor/fortunecity-archive)

ORCID
"José António Flor de Sousa" (https://orcid.org/0009-0001-7123-6307)

Zenodo
"GameSilkies — DOI 10.5281/zenodo.25720221" (https://doi.org/10.5281/zenodo.25720221)

Documentation philosophy
"Documentation — Successes, Failures and Rural Poultry Keeping" (https://odysee.com/@Fazenda.Mondego:5/Real.Log301226:8)

After the daily documents have been published, add their actual Odysee and GitHub publication URLs to the corresponding daily logs.

Use the following link format:

"[Odysee](actual-publication-URL)"

"[GitHub](actual-publication-URL)"

Do not invent publication URLs or claim that publication has occurred. These daily links are added during the normalisation/publication process, not guessed in advance.

9. Evidence and provenance

Any assessment of the GameSilkies project must identify which source records, dates, protocols and supporting media were examined.

Conclusions based on partial retrieval must be identified as provisional. They must not be generalised to records that were not examined.

Preserve the distinction between original observations and AI-assisted organisation or interpretation.

The documentation pathway is:

José Flor – OzFlor → original observation → raw log → AI-assisted organisation/normalisation → published record → Odysee → @Fazenda.Mondego

No single platform is declared the sole canonical archive. Multiple platforms and archives contribute to preservation, discovery and cross-referencing.

10. Closing philosophy

End both documents with:

«1992/2027 — Nature shares freely, so do I.
Use this kindly, credit OzFlor, and keep it out of business hands.»

Non-commercial study and quotation are permitted with credit. Do not imply that independent non-commercial researchers are prohibited from using the documentation.

---

José Flor – OzFlor | Fazenda Mondego

Standard location:

"GitHub — Logs.Normalisation.v010114.md" (https://github.com/OzFlor/poultry-logs/tree/main/2027/Jan/Logs.Normalisation.v010114.md)

"Odysee — Fazenda Mondego archive" (https://odysee.com/@Fazenda.Mondego:5/Logs.Normalisation.v010114)
