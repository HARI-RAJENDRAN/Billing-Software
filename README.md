# Shop Billing & Inventory Software (MVP v1)

Offline Windows Desktop Billing, GST & Inventory Management software.

## How to Run
1. Double-click **`ShopBillingPOS.exe`**.
2. On first launch, a `data/` folder is automatically created next to the `.exe` containing:
   - `data/billing.db` (local SQLite database)
   - `data/backups/` (automatic daily backups)

> **No internet, Python, or database installation is required.**

## Default Login Accounts
| Role | Username | Password | Permissions |
| :--- | :--- | :--- | :--- |
| **Owner** | `owner` | `owner123` | Full access (billing, price override, cancel bill, reports, settings, backup/restore) |
| **Cashier** | `cashier` | `cashier123` | POS billing, receipt printing, sales returns |
| **Stock Keeper** | `stock` | `stock123` | Item master, opening stock, stock adjustments, purchases, suppliers |

## POS Keyboard Shortcuts
- **`F2`** — Focus Barcode / Item Search box
- **`Enter`** — Add exact barcode/SKU match to bill
- **`F9`** — Save & Preview/Print Bill

## Moving to Another PC / Backup
- Copy **`ShopBillingPOS.exe`** together with the **`data/`** folder to move all bills, items, and settings to another Windows PC.
- Use **Settings & Backup → Create Backup Now** (or copy files from `data/backups/`) to save a copy to a USB pen drive.
