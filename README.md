# Bond Store Excel Workbook

<!-- workbook:start -->
**Last update 14/12/2026** · [Big Rework](https://github.com/Weegley/Bondstores-Form/commit/1551feabbb6365141f2a14868174987d993b275c) · [Full changelog](CHANGELOG.md)

<details>
<summary>Show changes</summary>

## What's New

### User Interface

- Added automatic full-screen mode for a cleaner working environment.
- Added **Show/Hide Interface** and **Save** buttons.
- Preserved worksheet tabs and horizontal and vertical scroll bars.
- Added interface state restoration when switching between workbooks.
- Improved active row and column highlighting and text contrast during data entry.

### Monthly Accounting

- Redesigned the **Create New Month** procedure.
- Added optional automatic backups before starting a new month.
- Added automatic backup naming (`Bond Stores YYYY-MM.xlsm`) with duplicate filename protection.
- Added exchange rate validation with support for both decimal separators (`.` and `,`).
- Added proper cancellation without modifying existing data.
- Added closing stock formula integrity checks.
- Improved stock transfer accuracy and performance.
- Preserved positive stock balances while excluding zero and negative balances from the transfer.

### Crew and Representative Management

- Added automatic column visibility updates when modifying the **Crew List** or **Reps List**.
- Improved handling of unused rows and columns.
- Optimized existing hide/unhide operations.

### Data Entry

- Improved `+` and `-` keyboard shortcuts for quick quantity adjustments.
- Restricted quantity adjustments to designated input ranges.
- Added protection against accidental formula modification.
- Improved decimal separator handling for prices and exchange rates.
- Added support for pasting multiple prices simultaneously.

### Protection and Reliability

- Added automatic worksheet and workbook structure protection on opening and saving.
- Restricted cell selection to editable areas.
- Improved error handling and restoration of Excel application settings.
- Fixed a missing closing stock formula.
- Improved compatibility with other simultaneously opened workbooks.

### Internal Improvements

- Refactored VBA code and removed redundant operations.
- Reduced unnecessary worksheet recalculations and screen updates.
- Optimized conditional formatting rules.
- Improved overall performance, maintainability and reliability.

</details>
<!-- workbook:end -->

---

### Macro-enabled Excel workbook for maintaining a ship’s bond store account.

The workbook is designed to track monthly bond store stock, crew purchases, representative issues, closing stock, stock value, and currency conversion. It combines formula-based calculations with VBA automation for routine monthly operations.

## Main features

* Monthly bond store stock accounting
* Opening stock, closing stock, and final stock calculation
* Crew bond tracking for up to 22 crew members
* Representative bond tracking in a separate section
* Automatic calculation of issued quantities and monetary value
* Rate of exchange field with automatic decimal separator normalization
* Printable price / stock list sheet
* One-click clearing of crew or representative bond entries
* Automatic hiding and unhiding of unused product rows
* Automatic hiding and unhiding of unused crew / representative columns
* “Create New Month” function to transfer remaining stock into the next month
* Keyboard shortcuts for fast entry:

  * `+` increases selected bond quantity by 1
  * `-` decreases selected bond quantity by 1

## Workbook structure

### WORKING

Main operational sheet.
It contains the opening stock, crew issue columns, representative issue columns, total calculations, closing stock, final stock, and stock value.

### PRICE

Printable stock / price list generated from the main working sheet.
It shows the remaining available stock in a cleaner format.

### Data

Reference sheet for crew list, representative list, and internal workbook settings.

## VBA automation

The workbook contains VBA macros for:

* clearing monthly issue data;
* hiding unused rows and columns;
* transferring closing stock to opening stock for the next month;
* updating the accounting month;
* entering a new rate of exchange;
* handling `+` / `-` keyboard shortcuts for faster data entry;
* normalizing decimal separators in price and exchange-rate cells.

## Typical monthly workflow

1. Enter or verify opening stock.
2. Enter crew and representative bond issues during the month.
3. Review calculated totals and final stock.
4. Print or export the price / stock list if required.
5. Run `Create New Month` to transfer remaining stock to the next month.
6. Enter the new rate of exchange when prompted.

## Notes

- This workbook is intended for practical onboard bond store accounting and is optimized for fast manual use in Microsoft Excel with macros enabled.
- Do not forget to unlock file after downloading! (Right click -> Properties -> Unlock)
