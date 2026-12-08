---
layout: page
permalink: /publications/
title: publications
description: publications grouped by authorship role (first author, corresponding author, co-author) in reverse chronological order.
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

Publications are organized by authorship role: **First Author** (4), **Corresponding Author** (0), and **Co-Author** (16). Any future paper where Qun Wang serves as both First and Corresponding Author will be listed under First Author with an explicit badge to avoid duplication.

## First Author

<div class="publications">
{% bibliography --query @*[role=first] %}
</div>

## Corresponding Author

_No corresponding-authored publications to date._

<div class="publications">
{% bibliography --query @*[role=corresponding] %}
</div>

## Co-Author

<div class="publications">
{% bibliography --query @*[role=coauthor] %}
</div>
