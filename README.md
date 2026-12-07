# Bulk Product Studio
Static browser application, no backend, installation, external libraries or database service.

## Run / deploy
Open index.html in Chrome or Edge, or upload index.html and app.js to the root of a GitHub repository. In Settings → Pages choose Deploy from a branch → main → / (root) → Save. Check GitHub Pages terms for your use case; other static hosts also work.

## Workflow
1. Select an image folder. Choose grouping: one product per folder, filename suffix grouping (e.g. bracelet-first.webp / bracelet-second.webp), or one product per image.
2. Set category ID, base image URL, URL path mode, SKU, price, sale price and stock. Save a named preset if desired.
3. Edit image priority tokens and SEO/HTML templates. Custom URL variables: {base}, {category}, {category_slug}, {folder}, {root}, {filename}, {relative_path}. Folder/filename components are URL-encoded. The source root is excluded unless root mode is chosen.
4. Generate products. Edit cells, select rows for bulk price/stock, remove rows. Setup changes require regeneration; this discards row edits. Title changes do not automatically overwrite manually editable slugs or SEO fields.
5. Export CSV (UTF-8 BOM, quoted fields including multiline HTML) or XLSX (literal text cells to preserve SKU formatting). CSV columns default to the supplied Jewlio 14-column schema. XLSX is a genuine Office Open XML workbook. Discount is rounded (MRP - sale)/MRP × 100; 699/499 gives 29%, not 57%.
6. History stores metadata, configuration and SKU list, not full rows unless optional CSV backup is enabled. Clear batch after export. Download a JSON backup regularly; browser storage can be deleted, has quota limits, and does not sync across devices. Export history records requested downloads, not confirmed website uploads. SKU continuation uses maximum numeric SKU per website/category/prefix, not live website inventory.

## Limitations
Images remain local. URLs are generated but not verified or uploaded. Use actual hosting paths. Folder access requires explicit selection. Settings/history are stored in localStorage; large CSV backups may exceed browser quota. No service worker, login, or central sync. Online hosted app needs initial page access; local files work without internet. CSV is intended for trusted product data; spreadsheet apps may interpret formula-like values when opening CSV. XLSX writes literal text instead. Check CSV importer requirements before production upload.

## V2 changes
Folder and filename URL segments are lowercase, whitespace becomes a hyphen, and existing underscores and extensions are preserved (extensions lowercase). Actual local files are not renamed; hosting must match the generated names. Duplicate generated URLs are rejected. Select All URLs in image_url for the Jewlio 14-column format. Templates support {image 1}, {image_1}, {image1}, and {all_images}; numbering follows image priority. Missing numbered image references stop generation instead of exporting broken placeholders. Regenerate after changing image order or templates. Manually edited URL cells do not automatically rewrite already-generated HTML descriptions.

## V3: persistent variable guides
Each template field now displays clickable variable chips, a persistent example, and an empty-field placeholder. Insert any numbered image; the HTML description also supports inserting a complete image tag. Hints are not exported unless explicitly inserted. The CSV column list shows the required format. Existing storage keys and export engine are unchanged.
