---
name: find-products
description: Search the internet for interior design products matching a design concept and save results as structured JSON or SQL output
argument-hint: <concept_code> <category> [--stores <store_list>] [--count <n>] [--format json|sql]
---

Search the internet for interior design products matching a design concept and save results as structured output.

Arguments: $ARGUMENTS

Parse the arguments: `<concept_code> <category> [--stores <store_list>] [--count <n>] [--format json|sql]`

Examples:
- `EN01 ceiling`
- `EN01 ceiling --stores ikea,zara_home --count 5`
- `EN02 ceiling --format sql`

Defaults:
- stores: specialty, ikea, zara_home
- count: 5 per store
- format: json

---

## Folder Structure

```
source/            ← Concept reference data (PDFs)
format/            ← Data format templates per category (*.md)
output/            ← Generated product files (JSON, SQL)
```

---

## Workflow

### Step 1: Read concept data

Read all PDFs in `source/` to extract the target concept's:
- Design philosophy and mood keywords
- Color palette and tone direction
- Material preferences
- Lighting strategy (for ceiling) or other category-specific attributes

### Step 2: Read format template

Read `format/{category}.md` to understand:
- SQL table definition (column names, types, constraints)
- Required fields (NOT NULL) and allowed values
- Korean descriptions for each enum value
- Search criteria hints at the bottom of the file
- Example INSERT statements

### Step 3: Show search criteria

Before searching, tell the user what you'll look for. Example:
```
I'll search for ceiling products for EN01 (Fresh Air Glow):
- Material: plaster, drywall, acoustic panel
- Form: flat, tray
- Tone: light_warm, light_cool
- Color: white, off_white
- Lighting: recessed, cove, pendant
- Room: living_room, dining_room, open_plan
- Style: minimalist, airy, Scandinavian
```

Wait for user confirmation or adjustments before proceeding.

### Step 4: Search by store

Run targeted web searches for each store:

**specialty** — Search broadly across multiple retailers:
- Home Depot: `site:homedepot.com {material} {category} {color}`
- Amazon: `site:amazon.com {product_type} {material} {style}`
- Lumens: `site:lumens.com {product_type} {style}`
- Manufacturer sites directly for specification-grade products

**ikea** — Search specifically on IKEA:
- Search: `site:ikea.com/us/en {type} {color} {style}`
- WebFetch works on IKEA — fetch product pages directly for image URLs and specs
- Key collections: STOCKHOLM, SKYMNINGEN, JETSTRÖM, NYMÅNE
- LED strips: ORMANÄS, MYRVARV, VATTENSTEN

**zara_home** — Search specifically on Zara:
- Search: `site:zara.com/us/en {type} {material}`
- WebFetch blocked (403) — rely on search result snippets for specs
- Always use `zara.com/us/en/` URLs, never `zarahome.com`
- Strong in: linen/paper pendants, natural material lampshades

### Step 5: Collect product details

For each product found, gather:
- **product_name**: Exact full product name
- **brand**: Brand name
- **product_url**: Individual product detail page URL (CRITICAL — see URL Rules below)
- **image_url**: Direct product image URL (no query parameters). Use WebFetch on the product page to extract og:image or primary img src. Set to `null` if unavailable.
- **price_usd**: Price in USD, or `null` with a `price_note` string explaining why
- **specs**: All available product specifications (material, dimensions, color, wattage, etc.)
- **Category metadata**: Map product attributes to the fields defined in the format template. Fill all NOT NULL fields. Use allowed values only.

### Step 6: Save output

Write to `output/` directory.

**Naming:** `{concept_code}_{concept_name}_{category}.json` or `.sql`
Example: `en01_fresh_air_glow_ceiling.json`

**JSON format** (default):
```json
{
  "concept": "EN01 - Fresh Air Glow",
  "concept_summary": "Brief concept description from PDFs",
  "products": {
    "lighting": [
      {
        "product_id": "L001",
        "product_name": "Full product name",
        "brand": "Brand name",
        "product_url": "https://...",
        "image_url": "https://... or null",
        "price_usd": 19.99,
        "specs": { },
        "ceiling_meta": { }
      }
    ],
    "ceiling_materials": [ ],
    "ikea": [ ],
    "zara_home": [ ]
  },
  "metadata": {
    "concept_code": "EN01",
    "concept_name": "Fresh Air Glow",
    "search_date": "YYYY-MM-DD",
    "total_products": 20,
    "sources": {
      "specialty_lighting": 5,
      "specialty_ceiling_materials": 5,
      "ikea": 5,
      "zara_home": 5
    }
  }
}
```

**SQL format**: INSERT statements matching the table definition in the format template.

**Product ID conventions:**

| Source | Lighting | Materials |
|---|---|---|
| Specialty | `L001`, `L002`... | `C001`, `C002`... |
| IKEA | `IKEA-L001`... | `IKEA-C001`... |
| Zara Home | `ZH-L001`... | `ZH-C001`... |

### Step 7: Validate all URLs

After saving, validate every URL in the output file:

**product_url validation:**
- Must be an individual product detail page (see URL Rules below)
- WebFetch the page to confirm it loads a real product page
- Must NOT be a 404, redirect to homepage, category page, search result, or blog post
- If broken: search for the correct product URL and replace it

**image_url validation:**
- Must be a direct image file URL
- Remove query parameters (`?`) that may break the URL
- WebFetch to confirm it returns an image (not 403, 404, or HTML page)
- If broken: try to extract the correct image from the product page, or set to `null`

**Report a summary:**
- Total URLs checked
- Product URLs fixed
- Image URLs fixed
- URLs set to null (unfixable)

---

## URL Rules

**Every `product_url` MUST be an individual product detail page, NOT a category, listing, search, or blog page.**

| Store | Valid Pattern | Invalid Pattern |
|---|---|---|
| IKEA | `ikea.com/us/en/p/{slug}-{article}/` | `ikea.com/us/en/cat/...` |
| Zara Home | `zara.com/us/en/{slug}-p{item}.html` | `zarahome.com/...` or category pages |
| Home Depot | `homedepot.com/p/{slug}/{sku}` | `homedepot.com/b/...` |
| Amazon | `amazon.com/{slug}/dp/{asin}` | `amazon.com/s?k=...` |
| Lumens | `lumens.com/{slug}-{sku}.html` | `lumens.com/{category}/` |
| Manufacturer | `/product/` or `/products/{id}` | `/products/` (listing) or blog URLs |

**Test:** "If a user clicks this link, will they see ONE product with an add-to-cart button?" If no, find the correct URL.

**Common mistakes to catch:**
- Category/listing pages instead of product pages
- Blog or editorial pages instead of product pages
- Zara Home using `zarahome.com` domain — always use `zara.com/us/en/`
- Search result pages
- Generic brand homepages

---

## Quality Checklist

Before finalizing output, verify:

- [ ] All `product_url` values are individual product detail pages
- [ ] All `image_url` values are direct image URLs (no `?` params) or null
- [ ] All required metadata fields populated (check format template for NOT NULL fields)
- [ ] `why_it_works` references the specific concept name and philosophy
- [ ] No duplicate products across store sections
- [ ] Product IDs follow naming convention
- [ ] `metadata.total_products` matches actual count
- [ ] `metadata.search_date` is today's date
- [ ] Prices in USD (or null with `price_note`)
