# Irving Mobile Car Detailing Co — handoff (2026-12-16)

Outcome: full GMB launch, car detailing, Irving TX.
- Name: Irving Mobile Car Detailing Co (GHL line already renamed)
- Domain: irvingcardetailing.us (registered 2026-12-16, autoRenew false)
- Address: 2400 W Shady Grove Rd, Irving, TX 75060
- Phone: +1 346-369-8901 (taken from Baytown Dumpster Rental Co, owner OK)
- Booking: https://irvingcardetailing.us/scheduling
- No mailbox (car detailing rule).

## Done
- [x] Domain registered; Cloudflare zone created, NS saved at Spaceship (hasslo/vivienne.ns.cloudflare.com), "I updated my nameservers" clicked (activation pending)
- [x] GHL number renamed; removed from dumpster IVR filter; added to detailing IVR (3f736aab) and verified via API

## To do
- [ ] Baytown dumpster site/scheduler still list +13463698901 (owner said remove number from Baytown; decide site/scheduler fate)
- [ ] Original site (own palette/type/layout/logo/copy/photos) + full SEO architecture, humanizer pass, seo_check 0 BLOCK
- [ ] Repo DaInfernalCoder/irvingcardetailing + deploy.yml; Worker custom domains apex+www; www->apex rule
- [ ] gmb-scheduler businesses.json (+sync, routes, deploy, Hetzner copy)
- [ ] Sheet row, Review Kit (profile-links after Google), quote roster, GMB-ADDRESS/PHONE CSVs, rank-grid portfolio, /make enqueue
- [ ] GMB pack (GMB-INFO.txt, logo, cover, storefront, business, products, SOURCES) from unused luxury media
- [ ] Search Console prompt
Next action: build the site (new builder ~/gmb-build/irving).
