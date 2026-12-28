# Shopify content applied (21 Nov 2026)

- `publish/` holds the exact HTML pushed to Shopify (product description, collection intro, collection guide metafield `custom.seo_guide`).
- `backup/product-live-before.html` is the product description as it was before the update. The collection description and SEO fields were empty before.
- Collection uses template `collection.kids`; the guide renders via section `collection-seo-guide` (theme change, needs publishing).
Full draft text applied live on 2026-11-21 08:57 UTC (replaces the condensed version previously in publish/product-description.html; HTML as pushed is in Shopify product description).

- Baby Quilts collection updated 2026-12-03 from drafts/baby-quilts/category-page.md (intro in description, guide + FAQ in custom.seo_guide, SEO title/meta). Previous SEO values in backup/baby-quilts-collection-before.md.

- Sleeping Bag collection updated 2026-12-09 from drafts/sleeping-bag/category-page.md (intro in description, guide + FAQ in custom.seo_guide, SEO title/meta). Description and SEO fields were empty before.

- 2026-12-14: Quilt and Comforters, Pillows and Throws, Play Mats and Diaper Changing Mat collections updated from their drafts (intro in description, guide + FAQ in custom.seo_guide, SEO title/meta). Previous SEO values in backup/four-collections-before.md. Corrections vs draft: Pillows (removed two products and embroidery claims not in the live collection; meta description reworded), Quilt and Comforters (size/contents wording adjusted: live products are Twin/Queen duvet cover + pillow shams).

- 2026-12-15: Baby Swaddles, Storage, New & Now (handle new-now) and Indoor Pillow collections updated from their drafts. New & Now: SEO title/meta and two sentences adjusted to baby and kids (live products are all baby/kids bedding). Indoor Pillow uses the default collection template, so section collection-seo-guide was added to templates/collection.json (committed; needs theme publish to show the guide). Previous SEO values in backup/four-collections-before.md.

- 2026-12-19: Outdoor Pillow, Duvet Covers (duvet-cover-main), Basket Collection, Sheet, Kids Duvet Covers (duvet-covers), Cot Fitted Sheet and Head Shaping Pillow collections updated from their drafts. Adjusted vs draft: Sheet (removed printed/paisley/embroidered mentions; live products are solid and percale), Duvet Covers (meta says textured, not striped), Outdoor Pillow (added listing-based note on outdoor fabric and filler vs cover-only). Old SEO in backup/four-collections-before.md. Outdoor Pillow, Duvet Covers and Basket Collection use the default template (guide section already published); the rest use the kids template.

- 2026-12-25: Quilts, Sheets, Cloth Organizer, Office, Accessories and Mini Quilted Bag collections updated from their drafts (intro in description, guide+FAQ in custom.seo_guide, SEO title/meta). All use the default template (guide section already live). Adjusted vs draft: Quilts (removed "printed quilt" wording; live designs are embroidered, hand-quilted, velvet/textured), Mini Quilted Bag (names both live products; zipper/padded handle per listings), Cloth Organizer (cotton canvas, zipper, window per listing), Office (leatherette finish, compartments per listing). Old SEO in backup/four-collections-before.md.

- 2026-12-28: Baby Nest, Cot Bumpers, Personalised, Baby Shower, Newborn (0-6 Months) and Birthdays collections updated from their drafts (kids template; guide section already live). Adjusted vs draft: Baby Shower (live collection is four baby quilts only, so "crib bedding designs" removed from intro/meta), Baby Nest (added listing's "supervised lounging and rest"), Cot Bumpers (added listing's tie straps and 25 cm x 400 cm size; safe-sleep wording kept), Personalised (states product descriptions do not currently set out customisation options), Birthdays (FAQ lists actual product types). Old SEO in backup/four-collections-before.md.
