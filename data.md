---
title: Data
permalink: /data/
feature_text: |
  <p style="color: white; font-size: clamp(9px, 2vw, 12px); text-shadow: 2px 2px 4px black;">Facing climate change challenges with scientific knowledge and practical solutions</p>
feature_image: "/assets/atmospheric_river_satellite.png"
excerpt: "PanLu global atmospheric river catalogue from ERA5: 1940–2025, 0.25°, six-hourly AR masks and event IDs, with Python code and static inputs. Download from Zenodo."
---

<div class="lab-page">

<h2 class="section-title" id="panlu-global">PanLu Global Atmospheric River Catalogue (1940&ndash;2025)</h2>

<p>The PanLu global atmospheric river (AR) catalogue provides <strong>6-hourly AR footprints and tracked event IDs</strong> derived from ERA5 on a <strong>0.25&deg; &times; 0.25&deg;</strong> latitude&ndash;longitude grid for <strong>1940&ndash;2025</strong>. The two NetCDF files contain a binary AR mask and tracked event IDs.</p>

<ul class="data-specs">
  <li><strong>Coverage:</strong> Global</li>
  <li><strong>Period:</strong> 1 January 1940, 00:00 UTC to 31 December 2025, 18:00 UTC</li>
  <li><strong>Resolution:</strong> 0.25&deg; &times; 0.25&deg;, 6-hourly</li>
  <li><strong>Release:</strong> Version 1.0, published 5 December 2026</li>
  <li><strong>Licence:</strong> <a href="https://creativecommons.org/licenses/by/4.0/">Creative Commons Attribution 4.0 International (CC BY 4.0)</a></li>
</ul>

<p>
  <a class="btn" href="https://doi.org/10.5281/zenodo.24423981">Download the dataset on Zenodo</a>
  <a class="btn btn--ghost" href="https://github.com/panmengxin/AR_database">GitHub catalogue guide</a>
</p>

<h2 class="section-title">Method and related references</h2>

<ul class="publication-list">
  <li><strong>Pan, M.</strong>, Hu, S., Zaitchik, B. F. &amp; Pan, W. K. (2025). <em>Contrasting historical trends of atmospheric rivers in the Northern Hemisphere.</em> npj Climate and Atmospheric Science, 8, 307. <a href="https://doi.org/10.1038/s41612-025-01191-w">[Link]</a></li>
  <li><strong>Pan, M.</strong> &amp; Lu, M. (2019). <em>A novel atmospheric river identification algorithm.</em> Water Resources Research, 55, 6069&ndash;6087. <a href="https://doi.org/10.1029/2018WR024407" target="_blank">[Link]</a></li>
  <li><strong>Pan, M.</strong> &amp; Lu, M. (2020). <em>East Asia atmospheric river catalog: annual cycle, transition mechanism, and precipitation.</em> Geophysical Research Letters, 47(15), e2020GL089477. <a href="https://doi.org/10.1029/2020GL089477" target="_blank">[Link]</a></li>
  <li><strong>Pan, M.</strong>, Lu, M. &amp; Lall, U. (2024). <em>Diversity of cross-Pacific atmospheric river main routes.</em> Communications Earth &amp; Environment, 5, 378. <a href="https://doi.org/10.1038/s43247-024-01552-y" target="_blank">[Link]</a></li>
</ul>

</div>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Dataset",
  "name": "PanLu Global Atmospheric River Catalogue from ERA5 (1940–2025, 0.25°, 6-hourly)",
  "description": "Six-hourly atmospheric river masks and tracked event IDs derived from ERA5 on a global 0.25° grid for 1940–2025. Detection evaluates latitudes at or poleward of 5° in both hemispheres. Includes portable Python detection and event-tracking code, monthly IVT thresholds and grid-cell areas.",
  "url": "https://panmengxin.github.io/mengxin_pan/data/",
  "sameAs": "https://zenodo.org/records/24423981",
  "identifier": "https://doi.org/10.5281/zenodo.24423981",
  "version": "1.0",
  "datePublished": "2026-12-05",
  "creator": {
    "@type": "Person",
    "name": "Mengxin Pan",
    "sameAs": "https://orcid.org/0000-0002-7419-2856"
  },
  "license": "https://creativecommons.org/licenses/by/4.0/",
  "temporalCoverage": "1940-01-01T00:00:00Z/2025-12-31T18:00:00Z",
  "keywords": [
    "atmospheric rivers",
    "PanLu",
    "ERA5",
    "AR detection",
    "event tracking",
    "global catalogue"
  ],
  "isAccessibleForFree": true,
  "distribution": [
    {
      "@type": "DataDownload",
      "name": "PanLu_ERA5_0p25deg_6hourly_AR_mask_1940-2025.nc",
      "encodingFormat": "application/x-netcdf",
      "contentUrl": "https://zenodo.org/records/24423981/files/PanLu_ERA5_0p25deg_6hourly_AR_mask_1940-2025.nc?download=1"
    },
    {
      "@type": "DataDownload",
      "name": "PanLu_ERA5_0p25deg_6hourly_AR_event_ID_1940-2025.nc",
      "encodingFormat": "application/x-netcdf",
      "contentUrl": "https://zenodo.org/records/24423981/files/PanLu_ERA5_0p25deg_6hourly_AR_event_ID_1940-2025.nc?download=1"
    },
    {
      "@type": "DataDownload",
      "name": "PanLu_code_v1.0.zip",
      "encodingFormat": "application/zip",
      "contentUrl": "https://zenodo.org/records/24423981/files/PanLu_code_v1.0.zip?download=1"
    },
    {
      "@type": "DataDownload",
      "name": "PanLu_static_inputs_v1.0.zip",
      "encodingFormat": "application/zip",
      "contentUrl": "https://zenodo.org/records/24423981/files/PanLu_static_inputs_v1.0.zip?download=1"
    }
  ]
}
</script>
