---
name: cite-nasa-data
description: Build a correct data citation and DOI for a NASA dataset from its metadata record, either a CMR UMM-C collection (Earth science, EOSDIS) or a PDS4 bundle or collection label (planetary). Use when a user asks how to cite a NASA dataset, wants a citation in a reference format (text, BibTeX, RIS), or needs the DOI for a dataset they used.
metadata:
  version: "1.0.0"
---

# Cite NASA data

Produce a dataset citation that a reader can follow back to the exact data
used. Every field in the citation must come from the metadata record or from
the user. Never invent or guess a DOI, author, year or version.

## Workflow

1. **Identify the record.** Get the metadata itself, not a summary of it.
   - Earth science (CMR): fetch the collection as UMM-C JSON, for example
     `https://cmr.earthdata.nasa.gov/search/concepts/<concept-id>.umm_json`, or
     search `https://cmr.earthdata.nasa.gov/search/collections.umm_json?short_name=<name>&version=<version>`.
     If the earthdata MCP server is connected, use its collection lookup instead.
   - Planetary (PDS): get the PDS4 XML label of the bundle or collection
     (`Product_Bundle` or `Product_Collection`). If the PDS MCP server is
     connected, use it to find the product by LID or title.
   - If the user cites a granule or single product, cite the collection or
     bundle it belongs to, and mention the granule or product ID separately.
2. **Pin the version.** A citation names one version. If the user did not say
   which version they used and several exist, ask. In EOSDIS each collection
   version usually has its own DOI.
3. **Extract the fields** using the mapping below.
4. **Check the DOI.** Confirm it resolves: `https://doi.org/api/handles/<doi>`
   returns `"responseCode": 1` for a registered DOI. If you cannot check it,
   say so in your answer. If the record has no DOI, cite without one and say
   so. Do not substitute a DOI from a related paper.
5. **Format the citation** (see Formats). Ask for the access date if the user
   wants one and did not give it; never fill it with today's date without
   saying so.
6. **Report gaps.** List any field that was missing or inferred, and where
   each value came from.

## Field mapping

### CMR UMM-C

| Citation part | UMM-C source (first match wins) |
|---|---|
| Creator | `CollectionCitations[].Creator`; else `DataCenters[]` with role `ORIGINATOR` |
| Year | `CollectionCitations[].ReleaseDate` (year); else `DOI` registration date from doi.org |
| Title | `CollectionCitations[].Title`; else `EntryTitle` |
| Version | `CollectionCitations[].Version`; else `Version` |
| Publisher | `CollectionCitations[].Publisher`; else `DataCenters[]` with role `ARCHIVER` or `DISTRIBUTOR` (the DAAC), plus "NASA" if not already part of the name |
| DOI | `DOI.DOI` (normally prefix `10.5067`) |
| Short name | `ShortName` |
| Landing page | `CollectionCitations[].OnlineResource.Linkage`; else `https://doi.org/<doi>` |

Notes:
- `DOI.MissingReason` (with `DOI.Explanation`) means the record has no DOI on
  purpose. Report the reason.
- `AssociatedDOIs` are related DOIs, not this dataset's DOI.
- `PublicationReferences` are papers about the data. Suggest citing them as
  well when the user describes the method, but they do not replace the dataset
  citation.
- `CollectionCitations[].OtherCitationDetails` sometimes holds the DAAC's
  preferred citation text. If it does, follow it and note that you did.

### PDS4 label

| Citation part | PDS4 source (first match wins) |
|---|---|
| Creator | `Identification_Area/Citation_Information/author_list`; else `editor_list` |
| Year | `Citation_Information/publication_year` |
| Title | `Identification_Area/title` |
| Version | `Identification_Area/version_id` |
| Publisher | "NASA Planetary Data System" (add the node, for example "Geosciences Node", if the label or user gives it) |
| DOI | `Citation_Information/doi` (normally prefix `10.17189`) |
| Identifier | `Identification_Area/logical_identifier` (LID), cited as `LID::version_id` (the LIDVID) |

Notes:
- PDS4 `author_list` is a single string, usually `Last, F.; Last, F.`. Keep
  its order. Do not reformat names you cannot split reliably.
- Older labels may have no `doi` element. The DOI may still exist; search
  doi.org or DataCite for the title before declaring it missing, and say where
  you found it.
- Always include the LIDVID. It identifies the exact bundle version even when a
  DOI covers several versions.

## Formats

Default, plain text (fits ESDIS and PDS guidance):

```
<Creator>. (<Year>). <Title> (Version <Version>) [Data set]. <Publisher>. https://doi.org/<DOI>. Accessed <YYYY-MM-DD>.
```

For PDS, add the LIDVID before the DOI: `... NASA Planetary Data System. <LID>::<version_id>. https://doi.org/<DOI>.`

BibTeX, when asked (use `@dataset` for biblatex, `@misc` for plain BibTeX):

```bibtex
@misc{<shortname_or_lid_tail>_<year>,
  author       = {<Creator>},
  title        = {{<Title>}},
  year         = {<Year>},
  version      = {<Version>},
  publisher    = {<Publisher>},
  doi          = {<DOI>},
  url          = {https://doi.org/<DOI>},
  note         = {Data set, accessed <YYYY-MM-DD>}
}
```

RIS, when asked: `TY  - DATA`, with `AU`, `PY`, `TI`, `ET` (version), `PB`,
`DO`, `UR`, `Y2` (access date), `ER  -`.

Wrap author names in braces in BibTeX when the creator is an organization
(`{{NASA/GSFC Ocean Biology Processing Group}}`) so it is not split.

## Answer layout

1. The citation, in the requested format.
2. The DOI on its own line, with whether it was checked.
3. A short source list: each field and where it came from.
4. Gaps or assumptions, if any.

## Examples of what not to do

- Do not use the DOI of a mission paper or algorithm paper as the dataset DOI.
- Do not cite "NASA" alone as the creator when the record names one.
- Do not drop the version, even when the DOI already implies it.
- Do not merge two collection versions into one citation.
