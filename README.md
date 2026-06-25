[Green Acres Scraper](https://apify.com/dadhalfdev/green-acres-scraper?fpr=data)

# 🏠 Green Acres Property Scraper

**[Green Acres](https://www.green-acres.com)** is an international real estate marketplace founded in **2004** and headquartered in **Paris, France**. Listings span homes, apartments, land, and commercial property across **many countries**. You can start from a search or region URL in France, Portugal, the UK, or elsewhere and still get consistent, structured records.

This actor turns those listing and detail pages into **structured, machine-ready data** without manual copying. Paste a Green Acres search or category URL, set how many properties you want, and the scraper walks the grid, opens each advert, and extracts price, location, specs, agency details, the full description—and **agency contact phone numbers** when the site exposes them (often the first thing people want for follow-up, lead lists, or CRM imports).

![Green Acres Website](https://images.apifyusercontent.com/cNDMm3dx_htoKzFVtgIGVUGMvI3uEf4NEScQHgpVbMA/w:1800/cb:1/aHR0cHM6Ly9pLmliYi5jby81V3FobkxLNS9TY3JlZW5zaG90LUZyb20tMjAyNi0wNC0xNS0xOS0wNS0zMi5wbmc.webp)

## 💡 Perfect for…

- **Buyers & investors:** Compare asking prices, surface areas, and price-per-m² across regions in one dataset instead of dozens of open tabs—and call agencies directly using the extracted **`contact_phone`** numbers when available.
- **Market analysts & researchers:** Track supply by locality, bedroom count, or price band; join outputs with other datasets using `url`, `address_*`, and timestamps.
- **Prop-tech & CRM tools:** Feed clean property records into your product. **`contact_phone`** is ideal for diallers, outreach, and matching leads to listings; combine it with `agency_name`, `agency_address`, and `image_url` for full enrichment workflows.
- **Data & ML pipelines:** Run NLP or classification on `description`; use `surface_area`, `rooms`, `bedrooms`, and `additional_features` as structured features.
- **RAG & assistants:** Chunk `description` and index with `url` and `address_locality` so answers cite the exact listing page.

## ✨ Why you'll love this scraper

- 🎯 **Start from any listing URL:** Use the same filters you use on the site (location, property type, price range), copy the address bar URL into `input_url`, and the scraper follows pagination to collect more cards until it reaches your cap.
- ⚙️ **Rich detail pages:** Each record includes main characteristics (address, surface, land, rooms, bedrooms), parsed **numeric** fields where applicable, agency block (reference, mandate, fees, price/m²), popularity-derived **published date**, and the long-form **description**.
- 📞 **Agency phone numbers:** Each advert pulls the **call** number exposed on the page (the same line agencies use for inbound enquiries) into **`contact_phone`**—so you can reach sellers or agencies without copying numbers manually from every listing.
- 🖼️ **Media:** Captures the **hero image** URL when the gallery is present.
- 🌍 **Multi-country:** Green Acres serves listings worldwide; **`currency`** is the **symbol** shown next to the price on the page (e.g. €, £, $) as returned by the site, not a guessed label.

## 📦 What’s inside the data?

For every property detail page scraped, you get:

| Field | Description |
| --- | --- |
| `url` | Canonical advert URL on Green Acres |
| `address_country` | Country from the listing (e.g. from schema.org address) |
| `address_locality` | City / area label (e.g. neighbourhood or town) |
| `surface_area` | Habitable surface as **float** (e.g. m²), parsed from the main characteristics |
| `land_area` | Land size as shown (string), when present |
| `rooms` | Number of rooms as **integer**, when present |
| `bedrooms` | Number of bedrooms as **integer**, when present |
| `additional_features` | Extra bullet lines from “main features” text (excluding duplicates of the icon row) |
| `agency_name` | Agency or seller name |
| `agency_kind` | Role line (e.g. “Agency”) when shown |
| `agency_address` | Agency address as a **single string** (multi-line where applicable) |
| `agency_reference` | Listing reference when shown |
| `agency_mandate_number` | Mandate number when shown |
| `agency_fees` | Fee text when the agency block includes a “Fees” row |
| `price_per_m2` | Price per m² as **float**, when present in the agency details |
| `view_count` | View count from the popularity block, when parsed |
| `published_date` | First-seen date as **ISO 8601 UTC** timestamp string, when parsed from popularity |
| `contact_phone` | **Agency / listing phone** for inbound calls (from the site’s call button, when shown)—high-value for outreach and CRM |
| `price` | Asking price as **float** |
| `currency` | Currency **symbol** from the price block (same as on the listing; e.g. €, £, $)—whatever the site renders |
| `image_url` | URL of the primary gallery image when found |
| `description` | Full visible description text from the advert body |

## 🚀 Quick start

1. **Open [Green Acres](https://www.green-acres.com)** (or a country site such as `.fr`, `.pt`, `.co.uk`) and run a search: choose region, property type, budget, or other options until you see the results you care about.
2. **Set `max_properties`** to how many property **detail pages** you want in the output (the scraper loads listing cards, turns pages when it can, then opens that many adverts). Per run, this is capped between **10** and **80**; the **default** is **50** if you leave the field on the platform default.
3. **Start** the run from the Apify Console (or call the API) and export your dataset as JSON, CSV, or Excel.

### Building your input URL (filters and sort)

The scraper does **not** expose Green Acres’ filters in a separate form. Instead, you define the search **on the website**: whatever appears in the address bar after you search is what the actor uses. That keeps the workflow identical to browsing.

1. **Search and narrow results** in your browser—location, property type, price range, surface, bedrooms, new build, etc. Use whatever filter panels or chips the site offers for that country.
2. **Sort the list** if you care about order (e.g. price ascending, newest first). Sorting usually updates the URL or the order of results the listing page will show; the scraper follows the same result list you see.
3. When the **grid of listings** matches what you want to scrape, **select the full URL** in the address bar (`https://…`) and copy it.
4. **Paste that string** into **`input_url`**:

- **Apify Console:** Input tab → `input_url` field, then save and run.
- **Apify API / clients:** Pass the same value in the JSON body as `"input_url"` when starting a run (e.g. `POST` to the runs endpoint with your actor ID and input payload).

If you change filters or sort later, copy the **new** URL again—each combination has its own link, so you always know exactly which slice of the market you are exporting.

---

### Tech details for developers 🧑‍💻

**Input Example**

```
{
  "input_url": "https://www.green-acres.fr/property-for-sale/nantes",
  "max_properties": 50
}
```

**Output Example**

```
{
  "url": "https://www.green-acres.pt/en/properties/apartment/se-funchal/Aacfytrmg17xwc1m.htm",
  "address_country": "Portugal",
  "address_locality": "Sé (Funchal)",
  "surface_area": 132.0,
  "land_area": null,
  "rooms": null,
  "bedrooms": 3,
  "additional_features": [
    "3 bathrooms",
    "Terrace",
    "Orientation: South, West"
  ],
  "agency_name": "HB Family Properties",
  "agency_kind": "Agency",
  "agency_address": "Rua Doutor João Abel de Freitas\n9300 Câmara De Lobos",
  "agency_reference": "20558330",
  "agency_mandate_number": "931-AW",
  "agency_fees": null,
  "price_per_m2": 6439.0,
  "view_count": 21,
  "published_date": "2026-02-19T00:00:00.000Z",
  "contact_phone": "+351 300 505 535",
  "price": 850000.0,
  "currency": "€",
  "image_url": "https://lb-eu.vizzit.com/962211a/Aacfytrmg17xwc1m/Photos/Aacfytrmg17xwc1m_1.jpg",
  "description": "City building with modern flats and good areas…"
}
```

**Parameters**

| Parameter | Type | Required | Default | Min | Max | Description |
| --- | --- | --- | --- | --- | --- | --- |
| `input_url` | string | Yes | `https://www.green-acres.pt/property-for-sale/funchal-municipality` | — | — | Full Green Acres **search results** URL from your browser after you apply filters and sort (see Building your input URL). |
| `max_properties` | integer | Yes | **50** | **10** | **80** | How many property **detail** pages to scrape and push to the dataset in a single run. |