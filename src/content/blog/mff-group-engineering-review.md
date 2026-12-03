---
title: 'Building MFF Group: Faster Pages, Smarter Media, Evidence-Based Debugging'
description: 'Lessons from a bilingual Next.js and Payload CMS website: responsive media, measured performance improvements, and tracing a browser cache failure.'
pubDate: 2026-12-03
coverImage: /uploads/mff-group.webp
---

[MFF Group](https://mf-project-eta.vercel.app/en) is a corporate website for Myanmar First Financial Group. I developed its English and Simplified Chinese experience, CMS-managed content, responsive navigation and media workflows, then investigated the performance and reliability issues that emerged during use.

This is a condensed account of the project's December 3, 2026 technical review. The most useful lesson was to measure each layer separately: page rendering, database access, asset delivery and the browser itself.

## A website the content team can maintain

The stack combines **Next.js, React, TypeScript and Payload CMS**, with PostgreSQL on Neon, deployment on Vercel, and public media delivered through Vercel Blob. Server Components handle content rendering; client-side components provide menus, language switching, video behavior and image galleries.

Company profiles, navigation, news, certificates and media relationships are editable in the CMS. Public queries exclude unpublished content, while authorized staff can work with drafts. Enquiries and subscriber records remain separate from public content.

The interface includes responsive company menus, keyboard-accessible image dialogs and English–Chinese navigation. Organization diagrams use HTML and SVG instead of large raster images.

## Finding the expensive parts

Repeated CMS reads, unnecessary relationship loading and long-distance database calls contributed to slow page display. I reduced duplicate queries, narrowed the data fetched for navigation and footer content, and aligned the Vercel function region with the database in Singapore.

Two separate historical audits recorded these results:

- **Query and media improvements:** average content-ready time fell from **4.53 to 3.12 seconds**, a reduction of **1.41 seconds (31.1%)**.
- **Function-region comparison:** with the same application revision, the average fell from **3.782 to 1.725 seconds**, a reduction of **2.057 seconds (54.4%)**.

Each audit covered the then-current 34 localized URLs at desktop and mobile widths: 68 cases. “Content ready” meant DOMContentLoaded plus visible page content, not completion of every image or video. These were sequential synthetic observations, not real-user Core Web Vitals. Worker counts also differed within the first baseline. **The two improvements must not be added together or treated as a guaranteed visitor experience.**

## Making media fit its job

Image compression alone was insufficient. Small cards were still capable of requesting large files. The implementation now supplies actual CMS image variants through `picture` and `srcset`, allowing the browser to choose an appropriate resource for its viewport and pixel density.

Across a selected set of **117 large raster images**, combined file size fell from **233.34 MB to 22.81 MB — a 90.23% reduction**. A separate mobile audit recorded the homepage's selected image payload falling from approximately **704 KB to 464 KB**, excluding video, fonts, scripts and HTML.

The upload workflow supports purposes such as cards, banners, documents and maps. Browser-side compression is followed by server-side Sharp processing, with bounded dimensions, metadata removal, transparency preservation and only the derivatives needed for that purpose. SVG logos remain vector assets. A dedicated mobile hero video reduced its file size by approximately **52.7%** compared with the desktop source.

## An image failure that was not an image-compression failure

Intermittent `ERR_CACHE_READ_FAILURE` messages affected images and a font, sometimes alongside HTTP 200. Rather than assume Blob overload or damaged WebP files, I checked downloads, decoded 151 certificate files and variants, and tested concurrent requests.

The decisive evidence came from a user-provided Chrome NetLog: response metadata was readable, but reading the cached response body returned `ERR_FILE_NOT_FOUND`, followed by `ERR_CACHE_READ_FAILURE`. That captured request failed while reading the local browser cache.

This established the immediate failure mechanism, **not why the cache body disappeared or whether every reported incident had the same cause**. Automatic retries were tested locally and removed; they were not shipped as a substitute for diagnosis. Raw browser logs remain private.

## Shipping with explicit limits

Validation included lint, TypeScript checks, production builds, input-validation tests and responsive browser checks. Server-side form validation was tightened, and navigation, language switching, focus restoration and media loading received targeted regression checks.

Long-term real-user LCP, INP and CLS measurements remain future work. The project demonstrated measurable reductions in selected page-display timings and media payloads, while keeping uncertain findings clearly separate from verified fixes.

**My takeaway:** responsive assets, efficient data access and deployment geography all matter. Reliable debugging starts by identifying the failing layer before changing the code.

[Explore the live MFF Group website →](https://mf-project-eta.vercel.app/en)

*Source: MFF Group Technical Delivery, Performance and Incident Review, December 3, 2026; project audit records and media-size measurements. Figures describe the recorded audit scope, not current universal performance guarantees.*
