# Item Finder — Claude Agent Instructions

## Project Overview

This project curates interior design products from the internet that match specific design concepts. Products are saved as structured JSON or SQL files following category-specific metadata schemas.

## Folder Structure

```
item-finder/
├── CLAUDE.md          ← Agent instructions & skill definitions
├── source/            ← Concept reference data (PDFs, images)
├── format/            ← Data format templates per category (*.md)
│   └── ceiling.md     ← Ceiling metadata schema + allowed values
└── output/            ← Generated product files (JSON, SQL)
```

### source/

Concept definition documents (PDFs). Contains:
- **EN Tips PDF**: Concept definitions (EN01, EN02, etc.) with Key Color Tone, Key Furniture & Detail, Key Light & Mood. Bilingual (EN + KR).
- **Inspiration PDF**: Mood stories, inspiration images, detailed concept breakdowns (Key Architectural Feature, Key Material & Texture, Key Color Tone, Key Furniture & Detail).

### format/

Markdown files defining the data schema for each product category. Each file contains:
- SQL table definition
- Property definitions with allowed values
- Korean descriptions for each value
- Search criteria hints
- Example inserts

### output/

Generated product data files.
- Naming: `{concept_code}_{concept_name}_{category}.json` or `.sql`
- Example: `en01_fresh_air_glow_ceiling.json`

---

## Session Start

When a session begins:
1. Read all PDFs in `source/` to understand available concepts
2. Read all `*.md` files in `format/` to know which categories are available
3. Be ready to search for products when the user asks

---

## Skills

### /find-products

**Description:** Search the internet for products matching a design concept and save results as structured JSON or SQL.

**Usage:** `/find-products <concept_code> <category> [--stores <store_list>] [--count <n>] [--format json|sql]`

**Examples:**
```
/find-products EN01 ceiling
/find-products EN01 ceiling --stores ikea,zara_home --count 5
/find-products EN02 ceiling --format sql
```

**Workflow:**

1. **Read concept data** — Read PDFs in `source/` to extract the target concept's design philosophy, color palette, material preferences, and mood keywords.

2. **Read format template** — Read `format/{category}.md` to understand:
   - Required fields and allowed values
   - Search criteria hints
   - SQL table structure (for SQL output)

3. **Show search criteria** — Before searching, tell the user what you'll look for:
   ```
   I'll search for ceiling products for EN01 (Fresh Air Glow):
   - Material: plaster, drywall, acoustic panel
   - Form: flat, tray
   - Tone: light_warm, light_cool
   - Color: white, off_white
   - Lighting: recessed, cove, pendant
   - Style: minimalist, airy, Scandinavian
   ```

4. **Search by store** — Run targeted web searches:
   - `specialty` — Home Depot, Amazon, Lumens, manufacturer sites
   - `ikea` — ikea.com (WebFetch works)
   - `zara_home` — zara.com (blocks WebFetch; use search snippets)
   - Other stores as specified

5. **Collect product details** — For each product:
   - Exact product name, brand
   - **Product detail page URL** (see URL Rules)
   - Image URL (when available)
   - Price (USD or null with `price_note`)
   - Specs (material, dimensions, etc.)
   - Category metadata mapped from the format template

6. **Save output** — Write to `output/` directory:
   - JSON format (default): structured product data
   - SQL format: INSERT statements matching the table in the format template

7. **Validate all URLs** — After saving, validate every URL in the output file:
   - **product_url**: Must be an individual product detail page (see URL Rules). WebFetch the page to confirm it loads a real product page, not a 404, redirect to homepage, or category page.
   - **image_url**: Must be a direct image file URL. WebFetch to confirm it returns an image (not a 403, 404, or HTML page). Remove query parameters (`?`) that may break the URL. Set to `null` if the image cannot be verified.
   - For any URL that fails validation, search for the correct URL and update the file.
   - Report a summary: how many URLs checked, how many fixed, how many set to null.

---

### /validate-urls

**Description:** Audit all product URLs and image URLs in an output file and fix broken ones.

**Usage:** `/validate-urls <file_path>`

**Example:**
```
/validate-urls output/en01_fresh_air_glow_ceiling.json
```

**Workflow:**

1. Read the file and extract all `product_url` and `image_url` values.
2. **Validate product_url** — For each URL:
   - Check pattern against URL Rules (correct store-specific format)
   - WebFetch the page to confirm it loads a real product detail page
   - If broken: search for the correct product URL and replace
3. **Validate image_url** — For each URL:
   - Confirm it's a direct image path (ends in `.jpg`, `.png`, `.webp` or is a known image CDN)
   - No query parameters (`?`) unless required by the CDN
   - WebFetch to confirm it returns an image (not 403/404/HTML)
   - If broken: try to extract the correct image from the product page, or set to `null`
4. Update the file with all corrections.
5. Report summary:
   - Total URLs checked
   - Product URLs fixed
   - Image URLs fixed
   - URLs set to null (unfixable)

---

## URL Rules

**Every `product_url` MUST be an individual product detail page.**

| Store | Valid Pattern | Invalid Pattern |
|---|---|---|
| IKEA | `ikea.com/us/en/p/{slug}-{article}/` | `ikea.com/us/en/cat/...` |
| Zara Home | `zara.com/us/en/{slug}-p{item}.html` | `zarahome.com/...` or category pages |
| Home Depot | `homedepot.com/p/{slug}/{sku}` | `homedepot.com/b/...` |
| Amazon | `amazon.com/{slug}/dp/{asin}` | `amazon.com/s?k=...` |
| Lumens | `lumens.com/{slug}-{sku}.html` | `lumens.com/{category}/` |
| Manufacturer | `/product/` or `/products/{id}` | `/products/` (listing) or blog URLs |

**Test:** "If a user clicks this link, will they see ONE product with an add-to-cart button?" If no, find the correct URL.

---

## JSON Output Schema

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

### Product ID conventions

| Source | Lighting | Materials |
|---|---|---|
| Specialty | `L001`, `L002`... | `C001`, `C002`... |
| IKEA | `IKEA-L001`... | `IKEA-C001`... |
| Zara Home | `ZH-L001`... | `ZH-C001`... |

### Specs object

Include all available specs. Use `null` for unknowns. Use `price_note` when price requires a quote.

---

## Store-Specific Tips

### IKEA
- Search: `site:ikea.com/us/en {type} {color} {style}`
- WebFetch works — fetch product pages directly for image URLs and specs
- Key collections: STOCKHOLM, SKYMNINGEN, JETSTRÖM, NYMÅNE
- LED strips: ORMANÄS, MYRVARV, VATTENSTEN

### Zara Home
- Search: `site:zara.com/us/en {type} {material}`
- WebFetch blocked (403) — rely on search snippets
- Always use `zara.com/us/en/` URLs, never `zarahome.com`
- Strong in: linen/paper pendants, natural material lampshades

### Specialty
- Search across: Home Depot, Amazon, Lumens, manufacturer sites
- Use WebFetch on manufacturer pages for detailed specs
- Mark quote-based pricing: `"price_usd": null, "price_note": "Quote-based"`

---

## Quality Checklist

Before saving output:

- [ ] All `product_url` values are individual product detail pages
- [ ] All required metadata fields populated (check format template for NOT NULL fields)
- [ ] `why_it_works` references the specific concept name and philosophy
- [ ] No duplicate products across store sections
- [ ] Product IDs follow naming convention
- [ ] `metadata.total_products` matches actual count
- [ ] `metadata.search_date` is today's date
- [ ] Prices in USD (or null with `price_note`)
- [ ] `image_url` included where available (null if not)
