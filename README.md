# Scope Ledger

A plain-English **carbon footprint calculator** for an organisation's fuel, electricity and
business travel, built on the same method and figures used in official UK carbon reporting —
written to be read and used by a non-technical client, not just a recruiter.

Built by **Charlotte Sim** — Environmental Earth Sciences graduate (University of St Andrews).

## What it calculates
- **Scope 1** (direct): natural gas, diesel and petrol from owned vehicles/combustion.
- **Scope 2** (purchased energy): grid electricity, location-based method.
- **Scope 3, Category 6** (business travel): rail and short-haul economy flights.
- **Scope 3, Categories 4 & 9** (freight and distribution): road (HGV), rail, sea and air freight,
  by tonne-km. Upstream and downstream transport use the same distance-based method, so one set of
  inputs covers both categories depending on which leg of the journey the figure represents.
- **Scope 3, Category 5** (waste generated in operations): general commercial waste to landfill,
  and electronic waste (WEEE) sent for recycling.
- Every entry is tagged **Measured** or **Estimated**, the same data-quality distinction used in
  real corporate GHG inventories.
- All 15 official GHG Protocol Scope 3 categories are shown as a framework for reference, with
  Categories 4, 5, 6 and 9 highlighted as the ones actually calculated here — the rest are listed
  for completeness, not populated with placeholder numbers.

## Why only Categories 4, 5, 6 and 9
These are the categories where activity data is directly collectable — utility bills, fuel
receipts, travel bookings, freight and waste records. The remaining Scope 3 categories typically
need supplier engagement or spend-based estimation, a data-collection problem more than a
calculation one.

## Data
Core factors from the **UK Government GHG Conversion Factors for Company Reporting 2026**
(DESNZ/DEFRA, published 11 June 2026, updated 31 July 2026), cited on the page. Scope 1 and 2
output is the same method a UK SECR (Streamlined Energy and Carbon Reporting) disclosure requires.

## How to use it
Open `index.html` in any web browser. Example data loads automatically — edit any field, or hit
**Clear all** to start from scratch.

## Tech
Single self-contained HTML file. No frameworks, no build step, no data leaves the browser.

## Hosting
Deployed via GitHub Pages from this repo.
