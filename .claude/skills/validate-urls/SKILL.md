---
name: validate-urls
description: Audit all product URLs and image URLs in an output file and fix broken ones
argument-hint: <file_path>
---

Audit all product URLs and image URLs in an output file and fix broken ones.

Arguments: $ARGUMENTS

Parse the arguments: `<file_path>`

Example: `output/en01_fresh_air_glow_ceiling.json`

---

## Workflow

### Step 1: Read the file

Read the JSON or SQL file and extract all `product_url` and `image_url` values. Build a list of every URL that needs validation, grouped by product.

### Step 2: Validate product_url

For each `product_url`:

1. **Pattern check** — Verify the URL matches the correct store-specific format:

| Store | Valid Pattern | Invalid Pattern |
|---|---|---|
| IKEA | `ikea.com/us/en/p/{slug}-{article}/` | `ikea.com/us/en/cat/...` |
| Zara Home | `zara.com/us/en/{slug}-p{item}.html` | `zarahome.com/...` or category pages |
| Home Depot | `homedepot.com/p/{slug}/{sku}` | `homedepot.com/b/...` |
| Amazon | `amazon.com/{slug}/dp/{asin}` | `amazon.com/s?k=...` |
| Lumens | `lumens.com/{slug}-{sku}.html` | `lumens.com/{category}/` |
| Manufacturer | `/product/` or `/products/{id}` | `/products/` (listing) or blog URLs |

2. **Live check** — WebFetch the page to confirm it loads a real product detail page. The page should show ONE specific product with product details visible.

3. **Fix if broken** — If the URL fails (404, redirect to homepage, category page, search page, blog):
   - Search the web for the correct product detail page using the product name and brand
   - Replace with the correct URL
   - If no correct URL found, flag for manual review

**Test:** "If a user clicks this link, will they see ONE product with an add-to-cart button?" If no, it's broken.

**Common mistakes to catch:**
- Category/listing pages instead of product pages
- Blog or editorial pages instead of product pages
- Zara Home using `zarahome.com` domain — always use `zara.com/us/en/`
- Search result pages
- Generic brand homepages

### Step 3: Validate image_url

For each `image_url` (skip if null):

1. **Format check**:
   - Should be a direct image path (ends in `.jpg`, `.png`, `.webp` or is a known image CDN like IKEA's image server, scene7, etc.)
   - No query parameters (`?`) unless absolutely required by the CDN
   - Remove trailing `?v=...`, `?auto=...`, `?quality=...` etc.

2. **Live check** — WebFetch the URL to confirm it returns an actual image (not 403, 404, or HTML page).

3. **Fix if broken**:
   - Try to extract the correct image from the product page (WebFetch the product_url and look for og:image meta tag or primary product img src)
   - If image cannot be found or verified, set `image_url` to `null`

### Step 4: Update the file

Write all corrections back to the file. Preserve the original file structure and formatting.

### Step 5: Report summary

Print a clear summary:

```
URL Validation Report
=====================
Total products checked: 20

Product URLs:
  Valid: 18
  Fixed: 1 (L003: updated to correct manufacturer page)
  Broken: 1 (ZH-L002: flagged for manual review)

Image URLs:
  Valid: 14
  Fixed: 1 (C001: removed query params)
  Set to null: 5 (Zara Home products — site blocks image access)

Total URLs checked: 40
Total fixes applied: 7
```
