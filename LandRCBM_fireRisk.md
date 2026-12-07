---
title: "LandRCBM_fireRisk Manual"
subtitle: "v.0.0.0.9000"
date: "Last updated: 2026-12-07"
output:
  bookdown::html_document2:
    toc: true
    toc_float: true
    theme: sandstone
    number_sections: false
    df_print: paged
    keep_md: yes
editor_options:
  chunk_output_type: console
link-citations: true
always_allow_html: true
---

# LandRCBM_fireRisk Module

<!-- the following are text references used in captions for LaTeX compatibility -->
(ref:LandRCBM-fireRisk) *LandRCBM_fireRisk*



[![made-with-Markdown](figures/markdownBadge.png)](https://commonmark.org)

<!-- if knitting to pdf remember to add the pandoc_args: ["--extract-media", "."] option to yml in order to get the badge images -->

#### Authors:

Céline Boisvenue <celine.boisvenue@nrcan-rncan.gc.ca> [ctb, cre], Dominique Caron <dominique.caron@nrcan-rncan.gc.ca> [aut], Susan Murray <murray.e.susan@gmail.com> [ctb]
<!-- ideally separate authors with new lines, '\n' not working -->

## Module Overview

### Module summary

`LandRCBM_fireRisk` combines a per-pixel burn probability with a per-pixel fire
susceptibility (the carbon that would be emitted to the atmosphere if a pixel
burned, from `LandRCBM`'s cohort and carbon-transfer tables) into a fire risk
raster.

This module does **not** estimate burn probability itself. Earlier versions ran
their own Monte Carlo ignition/escape/spread simulation internally; that logic
has moved out to two dedicated modules, `fireSense_burnProbability` and
`scfm_burnProbability`, which each estimate per-pixel burn probability by Monte
Carlo from their respective fire models (fireSense or scfm) and write it to
`sim$burnProbability`. `LandRCBM_fireRisk` simply reads that raster, whichever
of the two modules supplied it.

`sim$fireRisk` is `burnProbability * fireSusceptibility`.

### Module inputs and parameters

Describe input data required by the module and how to obtain it (e.g., directly from online sources or supplied by other modules)
If `sourceURL` is specified, `downloadData("LandRCBM_fireRisk", "..")` may be sufficient.

Run `fireSense_burnProbability` or `scfm_burnProbability` before `LandRCBM_fireRisk`
so that `sim$burnProbability` is available when `calculateFireRisk` runs.

Table \@ref(tab:moduleInputs-LandRCBM-fireRisk) shows the full list of module inputs.

<table class="table" style="margin-left: auto; margin-right: auto;">
<caption>(\#tab:moduleInputs-LandRCBM-fireRisk)(\#tab:moduleInputs-LandRCBM-fireRisk)List of (ref:LandRCBM-fireRisk) input objects and their description.</caption>
 <thead>
  <tr>
   <th style="text-align:left;"> objectName </th>
   <th style="text-align:left;"> objectClass </th>
   <th style="text-align:left;"> desc </th>
   <th style="text-align:left;"> sourceURL </th>
  </tr>
 </thead>
<tbody>
  <tr>
   <td style="text-align:left;"> burnProbability </td>
   <td style="text-align:left;"> SpatRaster </td>
   <td style="text-align:left;"> Per-pixel burn probability for this year, from either `fireSense_burnProbability` or `scfm_burnProbability`. </td>
   <td style="text-align:left;"> NA </td>
  </tr>
  <tr>
   <td style="text-align:left;"> cbm_vars </td>
   <td style="text-align:left;"> list </td>
   <td style="text-align:left;"> List of 5 data tables defining active cohorts in the current year: key, parameters, pools, flux, and state. This is created initially during the spinup and updated each year. </td>
   <td style="text-align:left;"> NA </td>
  </tr>
  <tr>
   <td style="text-align:left;"> cTransfers </td>
   <td style="text-align:left;"> data.table </td>
   <td style="text-align:left;"> Carbon transfer values table with associated disturbance names and IDs. </td>
   <td style="text-align:left;"> NA </td>
  </tr>
  <tr>
   <td style="text-align:left;"> rasterToMatch </td>
   <td style="text-align:left;"> SpatRaster </td>
   <td style="text-align:left;"> Raster template used to rasterize the fire susceptibility output. </td>
   <td style="text-align:left;"> NA </td>
  </tr>
</tbody>
</table>

Summary of user-visible parameters (Table \@ref(tab:moduleParams-LandRCBM-fireRisk))


<table class="table" style="margin-left: auto; margin-right: auto;">
<caption>(\#tab:moduleParams-LandRCBM-fireRisk)(\#tab:moduleParams-LandRCBM-fireRisk)List of (ref:LandRCBM-fireRisk) parameters and their description.</caption>
 <thead>
  <tr>
   <th style="text-align:left;"> paramName </th>
   <th style="text-align:left;"> paramClass </th>
   <th style="text-align:left;"> default </th>
   <th style="text-align:left;"> min </th>
   <th style="text-align:left;"> max </th>
   <th style="text-align:left;"> paramDesc </th>
   <th style="text-align:left;"> cacheKey </th>
  </tr>
 </thead>
<tbody>
  <tr>
   <td style="text-align:left;"> .runInitialTime </td>
   <td style="text-align:left;"> numeric </td>
   <td style="text-align:left;"> 0 </td>
   <td style="text-align:left;"> NA </td>
   <td style="text-align:left;"> NA </td>
   <td style="text-align:left;"> Describes the simulation time at which the first fire-risk estimate should occur. </td>
   <td style="text-align:left;"> TRUE </td>
  </tr>
  <tr>
   <td style="text-align:left;"> .runInterval </td>
   <td style="text-align:left;"> numeric </td>
   <td style="text-align:left;"> 1 </td>
   <td style="text-align:left;"> NA </td>
   <td style="text-align:left;"> NA </td>
   <td style="text-align:left;"> Years between fire-risk estimates. `NA` estimates once, at `.runInitialTime`. Each estimate uses that year's ignition/spread covariates and model predictions, held fixed across all `nIterations` draws. </td>
   <td style="text-align:left;"> TRUE </td>
  </tr>
  <tr>
   <td style="text-align:left;"> .useCache </td>
   <td style="text-align:left;"> logical </td>
   <td style="text-align:left;"> FALSE </td>
   <td style="text-align:left;"> NA </td>
   <td style="text-align:left;"> NA </td>
   <td style="text-align:left;"> Should caching of events or module be used? </td>
   <td style="text-align:left;"> TRUE </td>
  </tr>
</tbody>
</table>

### Events

- `init`: schedules the first `calculateFireRisk` at `start(sim)`.
- `calculateFireRisk`: computes `sim$fireSusceptibility` from `sim$cbm_vars`
  and `sim$cTransfers`, and sets
  `sim$fireRisk <- sim$burnProbability * fireSusceptibility`.
  Reschedules itself annually until `end(sim)`.

### Module outputs

Description of the module outputs (Table \@ref(tab:moduleOutputs-LandRCBM-fireRisk)).
`fireRisk` is `sim$burnProbability * fireSusceptibility`; see
`fireSense_burnProbability`'s or `scfm_burnProbability`'s manual (whichever
supplied `burnProbability`) for how to interpret it (in particular, it is a
per-year Monte Carlo estimate, not an exact probability, and does not capture
spatial dependence between pixels).

<table class="table" style="margin-left: auto; margin-right: auto;">
<caption>(\#tab:moduleOutputs-LandRCBM-fireRisk)(\#tab:moduleOutputs-LandRCBM-fireRisk)List of (ref:LandRCBM-fireRisk) outputs and their description.</caption>
 <thead>
  <tr>
   <th style="text-align:left;"> objectName </th>
   <th style="text-align:left;"> objectClass </th>
   <th style="text-align:left;"> desc </th>
  </tr>
 </thead>
<tbody>
  <tr>
   <td style="text-align:left;"> fireSusceptibility </td>
   <td style="text-align:left;"> SpatRaster </td>
   <td style="text-align:left;"> Raster of carbon emitted to the atmosphere if burned. </td>
  </tr>
  <tr>
   <td style="text-align:left;"> fireRisk </td>
   <td style="text-align:left;"> SpatRaster </td>
   <td style="text-align:left;"> Raster of fire risk to carbon. </td>
  </tr>
</tbody>
</table>

### Links to other modules

- `fireSense_burnProbability` or `scfm_burnProbability` (either one) must run
  before `LandRCBM_fireRisk`, supplying `burnProbability`.
- `LandRCBM`/`CBM_core` modules supply `cbm_vars` and `cTransfers`, used to
  compute `fireSusceptibility`.

### Getting help

-   provide a way for people to obtain help (e.g., module repository issues page)

## References

<!-- autogenerated from bibligraphy -->
