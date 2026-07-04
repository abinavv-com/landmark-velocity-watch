# Velocity Watch — Live Stockout Radar

A real-time demand-surge and stockout-prediction prototype built for Landmark Group (Lifestyle, Max, Splash, Home Centre, Centrepoint, Babyshop).

## The problem

Merchandisers see "inventory is low" after it's already too late. By the time a stockout shows up in a weekly report, the SKU has already been losing sales — and often still being advertised — for days.

## What this does

Tracks rolling sales velocity (units/hour) across ~28 synthetic SKUs, computes hours-until-stockout in real time (`stock ÷ recent-window velocity`), and flags risk tiers (critical < 6h, warning < 24h, healthy). A "Simulate Demand Surge" button runs a real, interval-driven data simulation — velocity climbs on an accelerating curve, the chart redraws every tick, stock depletes accordingly, and the risk tier flips live when the SKU crosses the critical threshold, revealing one-click "Reorder Now" / "Increase Price 15%" actions.

This is not a canned animation — the surge is computed from actual data mutations on every tick, independently verified against the stated math (velocity ↑ → hours-to-stockout ↓ → tier flips at the right threshold).

## Run it

Single self-contained HTML file, no build step, no server, no dependencies beyond a Google Fonts import (falls back to system fonts offline).

```
open index.html
```

## Status

Prototype / concept demo built with synthetic data ahead of a Landmark Group scoping call. Not connected to real inventory or sales systems.
