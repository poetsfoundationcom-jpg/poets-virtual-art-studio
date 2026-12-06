# Poets Foundation Virtual Art Studio — Prototype

This is an early browser prototype for the optional room-preview feature.

## Run it
Open `index.html` in a current browser. Upload a room photo, then drag and resize the ART 101 preview.

## Important limits
- This prototype contains one verified product example (ART 101), not the full 78-product Shopify catalog.
- It does not connect to Shopify APIs yet.
- It does not create orders, modify products, or change the existing cart or checkout.
- The product image is loaded from the public Shopify CDN.
- Custom dimensions are inquiry-only and require Poets Foundation approval.
- The frame display is illustrative, not a production frame configurator.
- The current prototype uses manual positioning. Automatic wall detection/perspective correction is a later development stage.

## Production connection
The next step is to configure Shopify Storefront API access with product/collection read access, then load the full catalog dynamically. Keep all API secrets private; a public Storefront token can be used in a browser only if Shopify's token type and access model explicitly support that use. Admin API secrets must never be placed in front-end code.
