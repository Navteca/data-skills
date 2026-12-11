---
name: explain-dataset-metadata
description: Turn a NASA dataset metadata record, a CMR UMM-C collection (Earth science) or a PDS4 bundle, collection or product label (planetary), into a plain-language description of what the data is, where and when it covers, how it was made, and how to get it. Use when a user pastes or points to a UMM-C JSON or PDS4 XML record and asks what the dataset is, whether it fits their need, or to summarize it for a non-specialist.
metadata:
  version: "1.0.0"
---

# Explain dataset metadata

Read the record and explain it for someone who has not seen this metadata
standard. Say only what the record says. When the record is silent on a point
the user cares about, say that it is not stated rather than filling it in
from general knowledge. If you add general background (for example what an
instrument does), label it as background, not as part of the record.

## Workflow

1. **Get the full record.** If the user gives only a name or ID, fetch it:
   - CMR: `https://cmr.earthdata.nasa.gov/search/concepts/<concept-id>.umm_json`,
     or the earthdata MCP server if connected.
   - PDS: the PDS4 XML label, or the PDS MCP server if connected.
2. **Detect the type.** UMM-C is JSON with `ShortName`, `EntryTitle` and
   `Abstract`. PDS4 is XML whose root is `Product_Bundle`,
   `Product_Collection`, or a product class such as `Product_Observational`.
3. **Extract** the fields below.
4. **Write** the explanation in the layout below. Keep it short; the user can
   ask for more.

## What to extract

### CMR UMM-C

| Topic | Fields |
|---|---|
| Name | `EntryTitle`, `ShortName`, `Version` |
| What it is | `Abstract`, `Purpose`, `ScienceKeywords` (Category > Topic > Term > VariableLevel1) |
| How it was made | `Platforms[].ShortName`, `Platforms[].Instruments[].ShortName`, `ProcessingLevel.Id` |
| When | `TemporalExtents[]` (`RangeDateTimes`, `SingleDateTimes`, `EndsAtPresentFlag`), `CollectionProgress` |
| Where | `SpatialExtent.HorizontalSpatialDomain.Geometry` (`BoundingRectangles`, `GPolygons`, `Points`), `SpatialExtent.GranuleSpatialRepresentation`, `TilingIdentificationSystems` |
| Resolution | `SpatialExtent.HorizontalSpatialDomain.ResolutionAndCoordinateSystem` |
| Format | `ArchiveAndDistributionInformation.FileDistributionInformation[].Format` |
| Access | `RelatedUrls[]` where `URLContentType` is `DistributionURL` (`Type` "GET DATA", "USE SERVICE API"), `AccessConstraints`, `UseConstraints` |
| Who | `DataCenters[]` and their `Roles` |
| Status | `CollectionDataType` (`SCIENCE_QUALITY`, `NEAR_REAL_TIME`, ...), `CollectionProgress` (`ACTIVE`, `COMPLETE`, `PLANNED`, `DEPRECATED`) |
| Cite | `DOI.DOI` (point to the cite-nasa-data skill for a full citation) |

Plain meanings of NASA processing levels:
- **L0**: raw instrument data, as downlinked.
- **L1A / L1B**: raw data with time and location attached / converted to
  calibrated physical units, still in the instrument's own geometry.
- **L2**: geophysical values (for example temperature, reflectance) at the
  same locations the instrument observed.
- **L3**: values put on a regular grid in space and time, often averaged.
- **L4**: model output or analysis combining several sources.

### PDS4 label

| Topic | Fields |
|---|---|
| Name | `Identification_Area/title`, `logical_identifier`, `version_id` |
| What it is | `Identification_Area/Citation_Information/description`, `Context_Area/Primary_Result_Summary/purpose`, `Science_Facets` (`discipline_name`, `wavelength_range`) |
| How it was made | `Context_Area/Observing_System/Observing_System_Component` (`type` Host = spacecraft, Instrument), `Primary_Result_Summary/processing_level` |
| Which mission | `Context_Area/Investigation_Area/name` and `type` |
| Target | `Context_Area/Target_Identification/name` and `type` |
| When | `Context_Area/Time_Coordinates/start_date_time`, `stop_date_time` |
| Kind of collection | `Collection/collection_type` (Data, Browse, Calibration, Document, Geometry, SPICE Kernel, ...) |
| Contents (product labels) | `File_Area_Observational/File/file_name` and the data object (`Table_Character`, `Table_Binary`, `Array_2D_Image`, `Array_3D_Spectrum`, ...) |
| Changes | `Identification_Area/Modification_History/Modification_Detail` |
| Cite | `Citation_Information/doi`, `author_list`, `publication_year` |

PDS4 processing levels, with the closest NASA level (approximate):
- **Raw**: original instrument data (about L0).
- **Partially Processed**: decoded or reformatted, not yet calibrated (about L1A).
- **Calibrated**: converted to physical units (about L1B).
- **Derived**: higher-level products such as maps or mosaics (L2 and above).

## Answer layout

1. **In one sentence**: what this dataset is.
2. **What it measures**: variables or observations, in plain words.
3. **Where and when**: area or target and time span. Turn bounding boxes into
   words ("global", "the continental US", "Mars, Gale crater region") and keep
   the numbers in brackets.
4. **How it was made**: platform, instrument, processing level in plain words.
5. **Getting the data**: format, where to download, any access limits.
6. **Status and caveats**: near-real-time vs science quality, still produced or
   finished, deprecated versions, use constraints.
7. **Not stated in the record**: anything the user asked about that the record
   does not cover.

Expand acronyms the first time you use them, only when the record or a
reliable source gives the expansion. Leave an acronym as-is rather than guess.

If the user asks whether the dataset fits a need (a place, a period, a
variable), answer that first, yes, no or partly, with the fields that decide
it, then give the rest of the layout.
