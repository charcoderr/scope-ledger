# Scope Ledger

A live **GHG Protocol Scope 1-3 calculator**. Job ads keep asking for "GHG Protocol familiarity" —
this is what that actually means in practice, built rather than just claimed: real UK Government
emission factors, correctly split across Scope 1, 2 and 3, sourced and labelled on the page.

Built by **Charlotte Sim** — Environmental Earth Sciences graduate (University of St Andrews).

## What it calculates
- **Scope 1** (direct): natural gas, diesel and petrol from owned vehicles/combustion.
- **Scope 2** (purchased energy): grid electricity, location-based method.
- **Scope 3, Category 6** (business travel): rail and short-haul economy flights.
- Every entry is tagged **Measured** or **Estimated**, the same data-quality distinction used in
  real corporate GHG inventories.
- All 15 official GHG Protocol Scope 3 categories are shown as a framework for reference, with
  Category 6 highlighted as the one actually calculated here — the rest are listed for
  completeness, not populated with placeholder numbers.

## Why only Scope 1, 2 and Category 6
These are the categories where activity data is directly collectable — utility bills, fuel
receipts, travel bookings. The remaining Scope 3 categories typically need supplier engagement or
spend-based estimation, a data-collection problem more than a calculation one.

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
