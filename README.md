# Clover Grove Lite

Static GitHub Pages version of Clover Grove.

## Features (client-side, no server)

- Live inventory editing with instant React updates
- Upload CSV / Excel inventory
- Generate unique UPC-A codes (prefix 2 default, correct check digit)
- Label Studio: live barcode label previews (JsBarcode)
- Download Excel matching Clover Inventory Import template structure
- LocalStorage persistence — data survives refresh

## Deploy

This repo is set up for GitHub Pages from the `main` branch root.

Live site: https://spellstackstudios.github.io/Clover-Grove-Lite/

Built with React + Vite. Source is in the original build; this repo contains the static `dist` output for Pages.

Core UPC + label features ported from the full Clover Grove project.
