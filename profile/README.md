# Barcivo

Browser-based barcode generator for UPC-A, EAN-13, EAN-8, Code 128, Code 39 and ITF-14.
Everything runs in the browser — no account, no upload, no saved data.

**[Barcivo barcode generator →](https://barcivo.com/)**

## Formats

| Format | Typical use | Character set |
| --- | --- | --- |
| UPC-A | North American retail GTIN | 12 digits |
| EAN-13 / EAN-8 | Retail GTIN outside North America | 13 / 8 digits |
| Code 128 | Inventory, asset tags, shipping labels | ASCII (sets A, B, C) |
| Code 39 | Industrial labels, legacy scanners | A–Z, 0–9, - . $ / + % and space |
| ITF-14 | Carton and pallet codes | 14 digits |

## What it does

- Enter the data, review the preview, then export
- Download SVG, 600 DPI PNG or vector PDF
- Check digits: modulo 10 for UPC-A and EAN, modulo 103 for Code 128
- Barcode data never leaves the browser; nothing is uploaded or stored

## Sizes and quiet zones

At X = 0.33 mm, UPC-A spans 113 modules = 37.29 mm, with nine blank modules on each side.
Code 128 reserves ten blank modules (3.3 mm) each side; `123456789012` in set C needs
121 modules = 39.93 mm. Multiply the module count shown under the preview by X to fit a label.

## Pages

- [UPC barcode generator](https://barcivo.com/upc-barcode-generator)
- [Code 128 barcode generator](https://barcivo.com/code-128-barcode-generator)

## Privacy

No account and no server-side processing. The page loads barcode and PDF libraries from
public CDNs; files are generated locally in the browser and downloaded to your device.
