# Product images

Served same-origin with the MCP endpoint at `/images/<SKU>/`. Each SKU has `thumb` (320x400) and
a gallery `01`..`0n` (640x800), each as WebP with a JPEG fallback. Every view of a SKU is cut from
one source image; gallery views after `01` are small rotations of it.

Same-origin with the SERVER is still cross-origin from inside the widget, which executes on a
host-controlled sandbox origin. That is why the deployment's public URL is declared in
`_meta.ui.csp.resourceDomains`.

## Where the images come from

Each SKU's `credit` in `data/catalog.json` (mirrored in `data/image_credits.json`) records it:

- `"source": "pexels"`: a stock photograph from Pexels, used under the Pexels License. Each one
  was reviewed at full size and kept only if no logo, wordmark, label text or brand-identifying
  design was visible anywhere in frame. `url` is the photo's Pexels page. Each photo was chosen
  for its own product, not drawn from a shared pool, and no two products share a photo. Where a
  garment is worn, the photo is cropped so that no face is visible. In sixteen of them a small
  logo, garment label, hanger tag, maker's stamp or background packaging is blurred (FC-ACC-005,
  FC-ACC-007, FC-ACC-008, FC-DRS-002, FC-DRS-003, FC-DRS-004, FC-DRS-008, FC-FTW-003, FC-FTW-006,
  FC-SHT-001, FC-SHT-005, FC-SHT-006, FC-SHT-009, FC-SHT-010, FC-TRS-007, FC-TRS-008), and fifteen
  are cropped to the product (FC-DRS-006, FC-FTW-007, FC-KUR-001, FC-KUR-002, FC-KUR-005,
  FC-KUR-006, FC-KUR-007, FC-KUR-009, FC-KUR-010, FC-SHT-006, FC-TRS-002, FC-TRS-005, FC-TRS-006,
  FC-TRS-007, FC-TRS-010).
- `"source": "generated"`: a plain synthetic image drawn by `scripts/build_images.py --source
  synthetic` (CC0-1.0). Used wherever a photo could not be verified free of brand elements.

Never add real retailer or brand product photography here, and check any replacement photo for
labels, tags, hardware stamps and packaging before committing it.
