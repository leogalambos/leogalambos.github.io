---
title: EGOTHOR v4
description: An embeddable Java full-text search library and a search service for regulated environments, with separate access policies for indexes and source documents.
hide:
  - navigation
---
<div class="project-lead is-violet">
  <div class="project-art" aria-hidden="true"><img src="../../assets/img/art-egothor.webp" alt="" loading="eager" decoding="async"></div>
  <div class="project-lead-breadcrumb"><a href="../">← All projects</a><span>EGOTHOR · SEARCH</span></div>
  <div class="lead-columns"><div><p class="overline">FULL-TEXT SEARCH · INFORMATION GOVERNANCE</p><h1>EGOTHOR v4</h1><p class="project-punchline">Embedded search and shared search for regulated environments.</p><p>Embed a Java full-text search library in an application or deploy a shared service with separate access policies for indexes and source documents.</p><div class="lead-links"><a href="https://www.egothor.org/v4/">Project documentation ↗</a><a href="https://github.com/Egothor/v4">Source repository ↗</a></div></div><div class="big-mark" aria-hidden="true">E4</div></div>
</div>
<div class="project-prose" markdown="1">
## Search and access control

- **Search Kernel.** The embeddable Java 25 library supports persistent indexes, Boolean queries, phrase and ordered proximity search, and top-K ranking with BM25 or TF-IDF. Each query runs against a pinned index generation. Applications that embed the kernel provide their own access control. [Search Kernel documentation](https://www.egothor.org/v4/kernel/)
- **Search Server.** The HTTP API and browser client use server-side authorization for index operations. Configurable index-level policies can account for clearance, classification, compartments and integrity, with Bell–LaPadula-style confidentiality rules, Biba-style integrity rules and optional conflict-of-interest controls. [Search Server security model](https://www.egothor.org/v4/search-server/security-model/)
- **Document Store and Document Server.** The store retains original sources with version history and provenance. The document service applies its own access policy when a user requests a stored source. [Document Store documentation](https://www.egothor.org/v4/document-store/)

[Explore the architecture map ↗](https://www.egothor.org/v4/architecture-map/)

## Continuity

The project continues the Egothor search-engine line first developed in 1998 and extends it to regulated deployments. For the earlier Java full-text search and stemming work, see the [historical portfolio](heritage.md).

<!-- Content owner: Leo Galambos. Review by: 2027-10-25. Sources: official EGOTHOR v4 documentation and public repository. -->
</div>
<div class="next-project"><a href="../">← Project overview</a><a href="../savrita/">Next: Savrita →</a></div>
