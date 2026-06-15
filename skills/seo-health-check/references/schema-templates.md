# Schema Templates (JSON-LD)

Paste-ready structured-data templates. In Phase 4, pick the ONE most valuable schema the site is
missing for its type, fill in the real values, and put it in the report as a copy-paste block. Each
goes inside the page `<head>` as:

```html
<script type="application/ld+json">
  ... the JSON below ...
</script>
```

Always tell the reader to validate at https://validator.schema.org and Google's Rich Results Test.
Replace every `<...>` placeholder. Never invent ratings or reviews — only include `aggregateRating`
if it matches a real, public source.

---

## LocalBusiness (local businesses)

Use the most specific subtype that fits (`Plumber`, `Dentist`, `Restaurant`, `Attorney`, `HVACBusiness`,
`AutoRepair`, etc.); fall back to `LocalBusiness`.

```json
{
  "@context": "https://schema.org",
  "@type": "<LocalBusiness or specific subtype>",
  "name": "<Business Name>",
  "image": "<https://.../photo.jpg>",
  "url": "<https://domain.com>",
  "telephone": "<+1-xxx-xxx-xxxx>",
  "priceRange": "$$",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "<123 Main St>",
    "addressLocality": "<City>",
    "addressRegion": "<ST>",
    "postalCode": "<ZIP>",
    "addressCountry": "US"
  },
  "geo": { "@type": "GeoCoordinates", "latitude": <lat>, "longitude": <lng> },
  "openingHoursSpecification": [
    { "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday","Tuesday","Wednesday","Thursday","Friday"],
      "opens": "08:00", "closes": "17:00" }
  ],
  "sameAs": [
    "<https://www.facebook.com/...>",
    "<https://www.google.com/maps/place/...>"
  ]
}
```

## Article / BlogPosting (blogs, content sites)

```json
{
  "@context": "https://schema.org",
  "@type": "BlogPosting",
  "headline": "<Article Title>",
  "image": "<https://.../cover.jpg>",
  "datePublished": "<YYYY-MM-DD>",
  "dateModified": "<YYYY-MM-DD>",
  "author": { "@type": "Person", "name": "<Author Name>" },
  "publisher": {
    "@type": "Organization",
    "name": "<Site Name>",
    "logo": { "@type": "ImageObject", "url": "<https://.../logo.png>" }
  },
  "mainEntityOfPage": "<https://domain.com/the-article>"
}
```

## Product (ecommerce / stores)

```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "<Product Name>",
  "image": ["<https://.../product.jpg>"],
  "description": "<Short product description>",
  "sku": "<SKU>",
  "brand": { "@type": "Brand", "name": "<Brand>" },
  "offers": {
    "@type": "Offer",
    "url": "<https://domain.com/product>",
    "priceCurrency": "USD",
    "price": "<29.99>",
    "availability": "https://schema.org/InStock"
  }
}
```

## SoftwareApplication / Organization (SaaS, software)

```json
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "name": "<Product Name>",
  "applicationCategory": "BusinessApplication",
  "operatingSystem": "Web",
  "offers": {
    "@type": "Offer",
    "price": "<19.00>",
    "priceCurrency": "USD"
  },
  "publisher": { "@type": "Organization", "name": "<Company>", "url": "<https://domain.com>" }
}
```

For a SaaS marketing homepage with no single product price, use `Organization` + `WebSite` instead:

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "<Company>",
  "url": "<https://domain.com>",
  "logo": "<https://.../logo.png>",
  "sameAs": ["<https://twitter.com/...>", "<https://www.linkedin.com/company/...>"]
}
```

## FAQPage (any site with a real FAQ section)

Only use when the questions/answers genuinely appear on the page.

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    { "@type": "Question", "name": "<Question?>",
      "acceptedAnswer": { "@type": "Answer", "text": "<Answer.>" } },
    { "@type": "Question", "name": "<Question 2?>",
      "acceptedAnswer": { "@type": "Answer", "text": "<Answer 2.>" } }
  ]
}
```

## BreadcrumbList (large sites, stores, deep blogs)

```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    { "@type": "ListItem", "position": 1, "name": "Home", "item": "<https://domain.com>" },
    { "@type": "ListItem", "position": 2, "name": "<Category>", "item": "<https://domain.com/category>" },
    { "@type": "ListItem", "position": 3, "name": "<Page>", "item": "<https://domain.com/category/page>" }
  ]
}
```
