[Chairish Scraper](https://apify.com/saswave/chairish-scraper?fpr=data)

## Chairish Scraper

Extract products, listings, and seller data from Chairish using a single scraper that supports product pages, search/collection pages, and store pages.

This actor is designed for market research, price tracking, catalog building, and competitive intelligence on the Chairish marketplace.

## Features

🔗 Supports multiple URL types:

- Product pages
- Search / collection pages
- Seller / store pages

🛋️ Extract full product details

💰 Pricing, discounts, and markdown detection

🖼️ High-resolution product images

📦 Availability & inventory signals

🚚 Shipping & pickup options

🧾 Seller metadata (location, history, stats)

🏷️ Categories & taxonomy

📐 Dimensions, materials, colors

❤️ Favorites count

⚡ Optimized for fast execution and large catalogs

## Use Cases

🛒 Marketplace Monitoring

Track new products and listings

Monitor price changes and discounts

Detect promoted or featured items

📊 Market & Pricing Analysis

Compare similar products across sellers

Analyze price positioning by category

Identify markdown and clearance items

🏪 Seller Intelligence

Analyze seller inventory

Monitor seller activity over time

Extract seller location and reputation signals

🤖 Automation & Data Pipelines

Build Chairish product databases

Feed BI dashboards or pricing tools

Schedule recurring crawls on Apify

Enrich internal product catalogs

## INPUT

Url provided can be 1 of the 3 format:

- Product: [https://www.chairish.com/product/31889925/](https://www.chairish.com/product/31889925/)
- Search: [https://www.chairish.com/collection/decor](https://www.chairish.com/collection/decor)
- Store: [https://www.chairish.com/shop/fnkgcc](https://www.chairish.com/shop/fnkgcc)

## OUTPUT

Direct Product URL

```
{
  "category_code": "LIGHTING:FLUSHMOUNT",
  "dealer_guid": "fnkgcc",
  "discount_percent": null,
  "first_image_sized_base_url": "https://chairish-prod.freetls.fastly.net/image/product/sized/33cd55a7-4916-430b-8a17-356e82d8a92f/vintage-ceiling-light-in-opal-white-glass-1950s-9827",
  "has_prop_65_warning": false,
  "id": 31889925,
  "image": [
    "https://chairish-prod.freetls.fastly.net/image/product/master/33cd55a7-4916-430b-8a17-356e82d8a92f/vintage-ceiling-light-in-opal-white-glass-1950s-9827",
    "https://chairish-prod.freetls.fastly.net/image/product/master/db83d4dc-b066-4fec-af1f-fdbd70dbb842/vintage-ceiling-light-in-opal-white-glass-1950s-3228",
    "https://chairish-prod.freetls.fastly.net/image/product/master/9c6966c3-398d-44d5-ae30-6eb07a22d059/vintage-ceiling-light-in-opal-white-glass-1950s-3632",
    "https://chairish-prod.freetls.fastly.net/image/product/master/662f0334-f9e3-4136-b356-01298764bc1e/vintage-ceiling-light-in-opal-white-glass-1950s-3791",
    "https://chairish-prod.freetls.fastly.net/image/product/master/e7017a1b-07af-4bd1-b6a5-c8f817a327d0/vintage-ceiling-light-in-opal-white-glass-1950s-6711",
    "https://chairish-prod.freetls.fastly.net/image/product/master/05c09cb3-524d-4905-aeef-e8f379448a21/vintage-ceiling-light-in-opal-white-glass-1950s-7381",
    "https://chairish-prod.freetls.fastly.net/image/product/master/b11b4c2a-28be-499e-89cc-fabe860e8f45/vintage-ceiling-light-in-opal-white-glass-1950s-7333",
    "https://chairish-prod.freetls.fastly.net/image/product/master/9f97a5ad-c755-4808-baf8-67724e1f37c5/vintage-ceiling-light-in-opal-white-glass-1950s-8927",
    "https://chairish-prod.freetls.fastly.net/image/product/master/1584079a-c89f-492e-bea8-2f6b2734872e/vintage-ceiling-light-in-opal-white-glass-1950s-2377",
    "https://chairish-prod.freetls.fastly.net/image/product/master/21deb5eb-70e5-45eb-9eef-1ac29730e341/vintage-ceiling-light-in-opal-white-glass-1950s-7620"
  ],
  "is_local_pickup_available": false,
  "is_markdown": false,
  "is_made_to_order": false,
  "is_newly_made": false,
  "is_on_hold": false,
  "is_on_private_sale": false,
  "is_on_private_sale_for_user": false,
  "is_on_public_sale": false,
  "is_pamono": true,
  "is_promoted_listing": false,
  "is_purchasable": true,
  "is_variant": false,
  "is_wholesale": false,
  "lead_time": null,
  "product_group_id": null,
  "product_state_display": "Listed for Purchase",
  "reserve_price": "559",
  "shipping_type_code": "S",
  "ships_to_country_codes": [
    "US"
  ],
  "spotlight_types": [],
  "taxonomy": "Lighting/Flush & Semi Flush Mounts/Flush Mounts",
  "title": "Vintage Ceiling Light in Opal White Glass, 1950s",
  "unit_type": "IT",
  "url": "https://www.chairish.com/product/31889925/vintage-ceiling-light-in-opal-white-glass-1950s",
  "your_price": {
    "display_type": "listed",
    "current": {
      "display": "$559",
      "value": 559,
      "verbose": "$559"
    }
  },
  "price": "559",
  "cubic_feet": 0.5086805555555556,
  "description": "Ceiling lamp with white opaline glass diffuser and black-painted metal frame, produced in the 1950s. The cylindrical shade offers a soft, even glow, making it ideal for hallways, entrances or living spaces. A simple yet elegant piece, characteristic of Italian lighting from the period.\nFits two E27 bulbs.\n\nCondition: good overall condition, with minor traces of use.\nSize: Diameter 30 cm – Height 16 cm\nUp to 250V (Europe/UK Standard).The wiring of this item may be original and might need replacement, if not specified otherwise.",
  "name": "Vintage Ceiling Light in Opal White Glass, 1950s",
  "color": "Black",
  "material": "Brass/Glass",
  "category": "Home & Garden > Lighting > Lighting Fixtures > Ceiling Light Fixtures",
  "currency": "USD",
  "item_condition": "UsedCondition",
  "availability": "InStock",
  "price_valid_until": "2026-02-06",
  "seller_name": "Uso Interno",
  "seller_image": "https://chairish-prod.freetls.fastly.net/image/account/sized/_____-account-avatar-placeholder-v2",
  "seller_city": "Savona",
  "seller_region": "",
  "seller_country": "",
  "depth": 11.81,
  "height": 6.3,
  "width": 11.81,
  "favorite_count": "1",
  "seller_sub_details": [
    "10+ sales",
    "Since 2021"
  ]
}
```

Product from Search

```
{
  "category_code": "LIGHTING:CHANDELIER",
  "dealer_guid": "updih8",
  "discount_percent": 45,
  "first_image_sized_base_url": "https://chairish-prod.freetls.fastly.net/image/product/sized/53b02f30-a011-44cf-9e2e-e86bbe68d90b/triad-15-pendant-by-apparatus-in-antique-and-blackened-brass-4449",
  "has_prop_65_warning": false,
  "id": 23808134,
  "image": {
    "src": "https://chairish-prod.freetls.fastly.net/image/product/master/53b02f30-a011-44cf-9e2e-e86bbe68d90b/triad-15-pendant-by-apparatus-in-antique-and-blackened-brass-4449?aspect=fit&width=320&height=320",
    "srcset": "https://chairish-prod.freetls.fastly.net/image/product/master/53b02f30-a011-44cf-9e2e-e86bbe68d90b/triad-15-pendant-by-apparatus-in-antique-and-blackened-brass-4449?aspect=fit&width=215&height=215 215w,https://chairish-prod.freetls.fastly.net/image/product/master/53b02f30-a011-44cf-9e2e-e86bbe68d90b/triad-15-pendant-by-apparatus-in-antique-and-blackened-brass-4449?aspect=fit&width=265&height=265 265w,https://chairish-prod.freetls.fastly.net/image/product/master/53b02f30-a011-44cf-9e2e-e86bbe68d90b/triad-15-pendant-by-apparatus-in-antique-and-blackened-brass-4449?aspect=fit&width=320&height=320 320w,https://chairish-prod.freetls.fastly.net/image/product/master/53b02f30-a011-44cf-9e2e-e86bbe68d90b/triad-15-pendant-by-apparatus-in-antique-and-blackened-brass-4449?aspect=fit&width=350&height=350 350w,https://chairish-prod.freetls.fastly.net/image/product/master/53b02f30-a011-44cf-9e2e-e86bbe68d90b/triad-15-pendant-by-apparatus-in-antique-and-blackened-brass-4449?aspect=fit&width=430&height=430 430w,https://chairish-prod.freetls.fastly.net/image/product/master/53b02f30-a011-44cf-9e2e-e86bbe68d90b/triad-15-pendant-by-apparatus-in-antique-and-blackened-brass-4449?aspect=fit&width=530&height=530 530w,https://chairish-prod.freetls.fastly.net/image/product/master/53b02f30-a011-44cf-9e2e-e86bbe68d90b/triad-15-pendant-by-apparatus-in-antique-and-blackened-brass-4449?aspect=fit&width=640&height=640 640w",
    "sizes": "(max-width: 480px) 170px,(max-width: 767px) 350px,(max-width: 991px) 150px,(max-width: 1199px) 215px,265px"
  },
  "is_local_pickup_available": true,
  "is_markdown": true,
  "is_made_to_order": false,
  "is_newly_made": false,
  "is_on_hold": false,
  "is_on_private_sale": false,
  "is_on_private_sale_for_user": false,
  "is_on_public_sale": false,
  "is_pamono": false,
  "is_promoted_listing": false,
  "is_purchasable": true,
  "is_variant": false,
  "is_wholesale": false,
  "lead_time": null,
  "product_group_id": null,
  "product_state_display": "Listed for Purchase",
  "reserve_price": "7999",
  "shipping_type_code": "W",
  "ships_to_country_codes": [
    "US",
    "CA"
  ],
  "spotlight_types": [
    {
      "value": "O",
      "display": "Curator's Boost"
    }
  ],
  "taxonomy": "Lighting/Chandeliers & Pendants/Chandeliers",
  "title": "Triad 15 Pendant by Apparatus in Antique and Blackened Brass",
  "unit_type": "IT",
  "url": "/product/23808134/triad-15-pendant-by-apparatus-in-antique-and-blackened-brass",
  "your_price": {
    "display_type": "listed_reduced",
    "is_reduced": true,
    "current": {
      "display": "$8,888",
      "value": 8888,
      "verbose": "$8,888",
      "discount": {
        "display": "45%",
        "suffix": "Off",
        "value": 45
      }
    },
    "prior": {
      "display": "$16,200",
      "value": 16200,
      "verbose": "$16,200"
    }
  },
  "price": "8888",
  "quantity": 1,
  "is_promoted": false,
  "search": "https://www.chairish.com/collection/lighting?page_size=96&page=1&bucket=treatment"
}
```

## 🛟 SUPPORT

Share your runs with the developer team and create issues on error to help us improve actor quality.

You might discover edge case we didn't test yet

We stay available anytime