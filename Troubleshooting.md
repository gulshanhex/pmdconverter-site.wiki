# Troubleshooting

- **No export offline on hosted site:** reconnect for verification, or run the installed local workspace. Saving drafts does not require export verification.
- **Word output differs from Microsoft Word:** use locally available fonts, inspect the PDF preview and check page breaks/tables. For exact source layout, export a PDF from Word first. PMD output cannot edit individual Word text blocks.
- **Wrong converter/mixed files:** use the handoff banner. Handoff preserves the actual file temporarily; stale/failed transfers should display a recoverable message. Keep the original file until conversion completes.
- **Storage blocked or full:** download a backup, free space and retry. Private modes may restrict IndexedDB. Do not clear data before backing up unsaved projects.
- **Two tabs edit a draft:** switch to the active tab or create a conflict copy. Cross-tab revision checks avoid silent overwrites.
- **Phone controls:** use Fit page, layer/property panels and numeric fields; unlock a layer before moving it. Hidden layers are omitted from export.
- **Old app/icons:** accept the app update or reload online. The service worker fingerprint changes with bundled asset bytes.

[Engine troubleshooting](https://github.com/gulshanhex/pmdconverter/wiki/Troubleshooting) · [Issues](https://github.com/gulshanhex/pmdconverter-site/issues)
