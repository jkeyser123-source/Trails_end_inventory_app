# Trails_end_inventory_app

AppSheet-based inventory and sales management system for a farm stand.

## Overview

This project manages inventory, sales, restocking, and vendor-related data for the farm stand using **Google Sheets** as the data source and **AppSheet** as the user interface.

The system is designed around preserving historical data while keeping current inventory and reporting automatically updated.

## Main Components

- **Products** — Master list of products, vendors, pricing, and current inventory.
- **Data Input Sheet** — Raw input from AppSheet, including restocks, pulled items, and weekly inventory counts.
- **Daily Input Log** — Processes daily activity and calculates inventory changes and sales.
- **Weekly Inventory** — Allows users to enter ending inventory counts at the Blue Stand.
- **Restock/Pulled** — Simple form for recording products added to or removed from inventory.
- **Vendor Statements** — Tracks sales and amounts owed to vendors.
- **Dashboard** — Provides an overview of inventory and sales information.

## Key Design Principles

- Historical transactions are preserved rather than overwritten.
- **Unit Price at Entry** is stored with each transaction so historical sales remain accurate when product prices change.
- Current inventory is calculated from recorded inventory activity rather than manually maintained.
- AppSheet actions are used for workflows that need to create or update records automatically.
- Google Sheets handles much of the underlying calculation and reporting logic.

## Development

The application is being developed incrementally in AppSheet and Google Sheets.

Changes should be tested before being introduced into the live application, particularly changes to:

- AppSheet actions
- Forms and column behavior
- Inventory calculations
- Pricing formulas
- Vendor statements
- Historical data calculations

## Status

**In development.**

The core inventory and data-entry workflows are operational, with ongoing work to improve pricing, reporting, testing, and overall app architecture.
