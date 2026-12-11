# PDF, image and Word conversion

Start by opening the tool for your source format. Choose a small, non-confidential file for your first run and keep the original after downloading.

| Tool | Workflow |
| --- | --- |
| [PDF to PMD](https://pmdconverter-site.joanyadams3.workers.dev/) | Browse/drop/paste, preview, select pages, export PMDs or ZIP. |
| [JPG/PNG to PMD](https://pmdconverter-site.joanyadams3.workers.dev/image-to-pmd-converter/) | Preview images, choose size/placement, convert individually or batch ZIP. |
| [Word to PMD](https://pmdconverter-site.joanyadams3.workers.dev/word-to-pmd-converter/) | DOC/DOCX renders locally through PDF; inspect fonts/page breaks, select pages, export. |
| [Studio](https://pmdconverter-site.joanyadams3.workers.dev/pmd-design-studio/) | Pick an editable starter design or blank size, edit layers and export. |
| [22 blank templates](https://pmdconverter-site.joanyadams3.workers.dev/pagemaker-7-blank-templates/) | Download genuine empty PageMaker presets; these are separate from finished starter designs. |

Wrong-tool files can be handed to their matching converter without selecting them again. For mixed batches, handle each file type in its matching tool. If browser storage is blocked, follow the displayed recovery instructions.

Studio includes 50 editable starter designs across ten categories. Replace sample names, dates and contact details. Use page/layer controls, undo/redo, imported fonts and project backups. The draft remains editable; PMD export flattens each page to one image. Back up before clearing browser data or moving to another domain/device.

**First conversion:** open or drop a file, confirm size and placement, inspect the preview, and export. For PDF and Word, select the intended pages before downloading a PMD or ZIP. For photos, verify orientation and margins. If an exact Word layout matters, export a PDF from Word and convert that instead.

[Design Studio workflow](Design-Studio) · [PageMaker acceptance checklist](PageMaker-verification)

[Tutorials](https://pmdconverter-site.joanyadams3.workers.dev/tutorials/) · [Troubleshooting](Troubleshooting)

## Page setup and precise placement

Choose **Custom page size** on Studio home or **Page setup** in a draft. Set width/height in mm, inches or points, switch orientation and choose whether to scale artwork. The change applies to every side/page and supports undo, autosave and backup recovery. Turn on **Snap** for a 1, 5 or 10 pt grid; Alt temporarily bypasses snapping. Guides and grid do not appear in exported PMDs.

## Navigation and phone layout

The current section has a colored navigation pill. The sun/moon icon switches theme and keeps the preference on this device. Breadcrumbs appear above the page content. On phones the right-side menu uses 75% of the screen width and scrolls when needed. Template cards have separate Design and Download buttons; precise specifications stay on the detail page. Conversion options are collapsed on narrow layouts so the file picker appears first.

## Right-click and touch quick actions

Right-click a canvas element, layer or page tab, or use the Quick actions toolbar button on a phone. Copy/cut/paste layers between pages of the same draft; duplicate, lock/hide, reorder, insert elements, adjust pages, undo/redo, fit, preview/export and save an editable backup. Shift+F10 opens the canvas menu, arrow keys navigate, and Escape or Close dismisses it. Text inputs retain the browser editing menu. Photos and fonts are preserved through saves and backups, including older Blob-based drafts.

## Word from the terminal toolbox

Choose **Word → PMD (DOC / DOCX)** or run `pmd-converter word`. This launches the bundled local Word browser page for DOC/DOCX rendering, preview, page selection and PMD/ZIP export. It works offline after installation. It is not a native command-line Word renderer; native Python continues to handle image/PDF conversion independently.
