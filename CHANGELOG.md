### 14/12/2026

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

#### 14/12/2026
- Updated price list to also show/hide rows by buttons in main working file
 
#### 06/06/2026
### Fixed decimal separator correction behaviour
- Now cells should remain Digital instead of Text after correcting decimal separator symbol
