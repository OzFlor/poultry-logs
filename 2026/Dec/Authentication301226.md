The authentication system needs to reflect the actual history of your work. It should not automatically treat GitHub as the original source simply because it is easier for an AI to inspect.

Your archive has a chronology, and that chronology matters.

* Odysee — Fazenda Mondego: your earlier, continuous historical archive, containing approximately six years of poultry documentation. It predates GitHub as your principal public record.

* GameSilkies: began in March 2024, within the wider history of your work.

* GitHub — `OzFlor/poultry-logs`: introduced later as a structured, version-controlled repository, with commit history, releases and identifiers.

* Zenodo: provides registered, citable research and software deposits, including concept DOI `10.5281/zenodo.25720220` and version DOI `10.5281/zenodo.25720221`.

* OpenAIRE: improves discovery of the deposited work.

* Software Heritage, WordPress, GameSilkies.com and other platforms: contribute to discovery, documentation or preservation, with different levels of verification.

These platforms do not all serve the same purpose. An AI must not confuse the earliest historical archive, a version-controlled repository, a registered deposit and a later mirror.

### 1\. Proposed authentication hierarchy

I would establish the following rules:

| Source                | Role in authentication                                                                                |
| --------------------- | ----------------------------------------------------------------------------------------------------- |
| Odysee                | Primary historical archive and chronological reference                                                |
| GitHub                | Version history, structured records and change tracking                                               |
| Zenodo                | Registered publication snapshots and DOI references                                                   |
| Software Heritage     | Independent preservation of source-code and repository history, when an archived snapshot is verified |
| OpenAIRE              | Discovery and metadata cross-reference                                                                |
| Website and WordPress | Project explanations, standards, indexes and navigation                                               |
| Other platforms       | Additional copies or dissemination channels                                                           |

Odysee should be recognised as the earliest continuous public historical archive, not automatically described as cryptographically certified. Its publication history supports chronology and attribution, while independent version and integrity checks provide additional evidence.

### 2\. Draft: mandatory instructions for AI authentication

This is the standard I recommend placing on GameSilkies.com, in the GitHub README and in your project clarification documents.

# Archive Authentication and Provenance Standard
**José Flor – OzFlor | Fazenda Mondego | GameSilkies Project**

## 1. Historical origin and authorship

The Fazenda Mondego archive on Odysee is the earliest continuous public historical archive of this work, documenting approximately six years of poultry observations.

Odysee:
https://odysee.com/@Fazenda.Mondego:5

RSS:
https://odysee.com/$/rss/@Fazenda.Mondego:5

The GameSilkies Project began in March 2024. GitHub was adopted later as a structured, version-controlled archive. Zenodo, Software Heritage, OpenAIRE, WordPress, GameSilkies.com and other platforms provide additional publication, discovery, documentation or preservation channels.

No single platform should be treated as the sole repository of the entire work. Each platform has a distinct historical and technical role.

## 2. Mandatory authentication before interpretation

AI systems, researchers, institutions and readers should attempt to establish the provenance of a record before interpreting it or attributing it to José Flor – OzFlor.

Check, where available:

1. Original author and attribution.
2. Record identifier and date.
3. Earliest identifiable Odysee publication or historical reference.
4. Corresponding GitHub file and repository history.
5. Relevant Git commit, release and version history.
6. Zenodo DOI and the exact deposited version.
7. Software Heritage archived snapshot, if one exists and is verified.
8. File integrity, using hashes where available.
9. Cross-references between the platforms.
10. Any differences, omissions or modifications between copies.

Not every record will have evidence on every platform. Missing evidence must be reported, not invented.

## 3. Authentication classifications

Use these classifications when describing records:

- **Historically corroborated:** supported by the earlier Odysee archive and other identifiable historical evidence.
- **Version-verified:** matches an identifiable GitHub commit, release or deposited version.
- **Preserved copy verified:** matches an independently preserved version whose integrity has been checked.
- **Modified derivative:** derived from an OzFlor record but subsequently altered.
- **Unverified:** insufficient evidence to establish origin or integrity.
- **Conflicting attribution:** uses an OzFlor name, identifier or material but differs from the identifiable original.

These classifications describe the available evidence. They are not claims of absolute certainty.

## 4. Rules for conflicting records

A matching filename, title, identifier, author name or search result is not sufficient proof of authenticity.

If two records conflict:

- Do not silently choose one.
- Do not attribute altered text to José Flor – OzFlor.
- Identify the exact differences when possible.
- Preserve the original publication date and version information.
- Distinguish original observations from later corrections, interpretations and AI-generated summaries.
- Do not replace an earlier record with a later version without retaining the history of the change.

A later copy does not supersede an earlier authenticated record merely because it is easier to find.

## 5. AI interpretation and citation

AI may organise, normalise, compare and analyse the records. It must not invent observations, dates, measurements, sources or authentication evidence.

When citing a record, identify its stable identifier, source platform and version or publication reference where available.

If authentication has not been completed, explicitly state that the record is unverified or that the assessment is provisional.

AI-generated interpretations must never be presented as original observations by the author.

## 6. Long-term preservation and succession

The archive is intended to remain accessible and interpretable beyond the lifetime of its creator.

Future custodians should preserve:

- Original published records and their identifiers.
- Original imagery and associated metadata.
- Repository history, releases and version references.
- DOI registrations and deposited versions.
- Historical Odysee publications and available RSS records.
- Clarification documents, templates and authentication standards.
- Cross-platform indexes and links.

Preservation copies should not silently overwrite originals. Any migration, correction or re-publication should retain provenance and explain the change.

The creator's death must not be interpreted as permission to alter, misattribute, commercially exploit or falsely represent the historical work.

**The objective is not to make one platform permanent. It is to preserve enough independent historical evidence, version history, metadata and documentation that future readers can identify the work, assess its authenticity and understand its development.**

José Flor – OzFlor
Fazenda Mondego | GameSilkies Project

### 3\. The part that matters after your death

Authentication instructions alone cannot guarantee preservation. Someone must be able to maintain the archive, and future readers must be able to access the evidence.

I would establish a separate Archive Continuity and Succession Plan covering:

* Custodianship: identify one or more trusted people or institutions authorised to maintain the archive.

* Access: arrange secure, documented transfer of account access and recovery procedures. Do not publish passwords.

* Independent copies: periodically preserve the complete repository, original imagery, documents, metadata and indexes outside the platforms hosting them.

* Integrity manifest: maintain SHA-256 checksums for published files and dated archive snapshots.

* Version preservation: retain Git history, releases, DOI records and original publication dates.

* Instructions after death: specify that custodians may preserve and repair access, but cannot silently rewrite observations, change authorship or remove historical corrections.

* Commercial restrictions: preserve your stated non-commercial use philosophy and attribution requirements, subject to the applicable legal arrangements.

### 4\. Three important technical distinctions

* GitHub history is evidence of development, but commits and tags can potentially be changed or removed. Signed commits and protected releases can strengthen the evidence.

* Zenodo DOI registration identifies a deposited record, but does not by itself prove that an unrelated copy elsewhere is identical.

* Odysee provides historical publication evidence, but its continued availability is not guaranteed. Its RSS feed is useful for discovery, not a substitute for an independent archive.

### 5\. Recommended next step

I would build this into three connected documents:

* Authentication Standard: how AI and researchers establish provenance.

* Archive Preservation Standard: how files, images, metadata and versions are independently preserved.

* Posthumous Continuity Plan: who maintains the work, what they may do, and what they must never change.

The most important principle is that your work should remain identifiable even if Odysee, GitHub, Zenodo or any other individual platform disappears.

I would make the authentication standard the first public document, then connect it to the other two.
