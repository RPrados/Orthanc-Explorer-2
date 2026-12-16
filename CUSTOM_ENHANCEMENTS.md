# Local enhancements and changelog

This fork is an experimental, site-specific extension of Orthanc Explorer 2. It is not an official Orthanc release and should be validated in a test instance before production use.

## Configuration example

[`examples/orthanc-explorer-2.json`](examples/orthanc-explorer-2.json) is a complete starting point. Add its `UiOptions` entries to the `OrthancExplorer2` section of the existing configuration; do not duplicate the `OrthancExplorer2` root key across configuration files.

### Modality groups

`DicomModalitiesGroups` assigns configured remote modality keys to named groups. `DicomModalitiesUnclassifiedGroup` is the fallback group. Both use the same default folder icon, and either can override it with `Icon`.

Remote modalities are loaded when the DICOM Modalities panel or Send To menu opens, rather than during OE2 startup. Expanding a modality group performs C-ECHO only for that group; the group refresh button repeats the check.

### Label groups

Enable `LabelsGrouping` to organize labels dynamically using a separator (default: `-`). For example, `COG`, `COG-CT` and `COG-CT-followup` form a tree. `MaxLevels`, `Nodes`, `UnclassifiedGroup` and `DefaultCollapsed` are optional.

Clicking a branch filters the study list using any label in that branch. `Without labels` is kept as a separate study filter. Group counters represent unique matching studies, not the sum of child counters.

### Study list

On databases with Extended Find, the study list offers 50, 75, 100 and `All (paginated)` result sizes. The last option still retrieves pages of 100 studies, avoiding a full result download. Previous/next controls replace infinite-scroll loading.

The study-date picker retains its predefined ranges and adds `From` / `To` fields inside the picker. Focus a field then click a calendar date to fill it. One value filters one day; two values filter the inclusive range.

## Changelog

### 2026-12-16 — label grouping, study paging and date range

- Added dynamic hierarchical label grouping, label search, refresh and unique-study counters.
- Added `Without labels` as a first-class study filter in the label area.
- Added deferred loading of remote modalities for the sidebar and Send To menu.
- Added modality search, group connectivity summaries, per-group C-ECHO refresh and detailed connection tooltips.
- Unified modality-group icons and fixed sidebar group layout/refresh-button alignment.
- Replaced study-list infinite scrolling with selectable page sizes and previous/next navigation.
- Added manual From/To range fields inside the study-date picker.

### 2026-10-02 — modality groups

- Added configurable DICOM modality groups, fallback group, display aliases and initial collapsed state.
- Added lazy group-level C-ECHO checks and error reporting.

## Evaluation build

`prebuilt/windows-x64/OrthancExplorer2.dll` is a Windows x64 Release evaluation build.

- Build source: OE2 `mainline` snapshot.
- Orthanc Server tested locally: 1.13.0 on Windows x64.
- SHA-256: `4E5CFD34F2BF464179B345E577DEFBBC3C6AED41A9673C392A891A2FA7406013`.

