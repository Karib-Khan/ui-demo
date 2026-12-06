# Madinah Furniture Buyer — redesign demo

## Preview
Open `index.html` in any browser. No build tool, Node.js, React, Docker, or server is required. Internal links, mobile navigation, FAQs, and WhatsApp request generator work locally.

## Pages
Home, Services, 4 service-detail pages, About, Pricing Guide, Areas, FAQ, Blog, Contact.

## Verified from the original website
- Phone / WhatsApp: 0509653244 (+966509653244)
- Primary location: Al Madinah Al Munawwarah, Saudi Arabia
- Purchases: used furniture, appliances, air conditioners including broken units, aluminium windows/doors/kitchens
- Offered process: send photos, preliminary offer, on-site pickup, dismantling/loading, cash payment after inspection
- Original local areas: Quba, Aziziyah, Awali, Khalidiyah, Iskan, Arid, Difa, Harra Sharqiya, Qurban, Sultana

## IMPORTANT before publishing
1. This is a proposal/demo — confirm the display brand and approved messaging with the client.
2. Photographs are external Unsplash image URLs; they require an internet connection. Replace with licensed, compressed **local WebP** photos before publishing. They illustrate services and are **not** customer photos or completed projects.
3. Replace demo blog cards with properly authored articles, preserving URLs and content from the live original blog.
4. **SEO migration:** do not replace the established site's service pages blindly. Crawl/export all existing URLs, identify ranking pages, preserve them or map them to relevant new pages via server-side 301 redirects. Maintain Google Search Console and analytics access.
5. Existing original URLs such as /what-we-buy/, /prices/ etc. were not fully inventoried. Update sitemap/canonical URLs and redirects to reflect the final WordPress slugs. Local file paths (.html) are only for the static demo.
6. Verify local details, business name, original business images, and claims before launch. No fabricated reviews, ratings, awards, address, or pricing are included.
7. WhatsApp lead form **does not submit to a backend**; it creates a prefilled WhatsApp chat. Visitors then manually share photos. Do not promise form data capture until an integration is added.
8. Schema uses LocalBusiness with city-only address; add precise verified NAP/address, business hours, image and social profiles only if supported by real data. FAQPage structured data is for machine readability and does not guarantee Google FAQ rich results.
9. Google Fonts and external stock photos need a network connection; locally stored fallbacks/fonts can be added for full offline deployment.
10. Rebuild in WordPress/Elementor after design sign-off, ensuring SEO metadata, template logic, compression, accessibility and redirects are applied in production.

## SEO/AEO/GEO setup included
Arabic semantic headings, per-page title/description/canonical, Open Graph tags, valid JSON-LD LocalBusiness/Page/FAQPage, linked dedicated service pages, city-specific copy, direct FAQ answers, sitemap and robots.txt. These are groundwork, not guarantees of Google or AI search rankings.

## V2 source and animation notes
Updated from the accessible original homepage, service directory, areas, about, contact and FAQ. The original pricing page was inaccessible; pricing text is a general explanation based on the original FAQ, not a verified price list. Older About/Blog text mentioning Eastern Province was excluded as inconsistent with Madinah coverage. Original logo artwork was not available; wordmark reproduces the original header text, with a provisional MF monogram. Original individual service and district URLs, English content and privacy policy are not fully migrated. Existing demo URLs require a migration map before publication. Images and GSAP CDN require internet; carousel works without GSAP. Custom events hero:change and lead:click are dispatched locally; no analytics account is configured. Browser rendering and remote image availability have not been verified in this environment.
