# Merged Excel Builder

A free browser tool that turns a supplier's invoice PDF into the short, category-wise merged Excel a courier asks for before an electronics shipment goes out, matched to the invoice total to the cent. A BOM or supplier Excel works too, and can be checked line by line against the invoice.

**Live tool:** https://hariharanb528-hue.github.io/Merged_Excel_Builder/

## The problem

An electronics import can carry 200–300 different parts. Before it ships, the courier wants a merged sheet with one line per component category (capacitors, resistors, ICs, connectors…) showing the number of lines, total quantity and total value.

Done by hand, that took 30–40 minutes per shipment: tagging every line, adding up each category, and re-checking that the totals still matched the invoice.

There was a second, hidden problem: **the Excel downloaded from a distributor's website doesn't always match the actual invoice.** Lines can come with a blank part number or description, so a summary built from the export can be short a line, or a few dollars off, compared with the invoice that customs checks.

## The solution: start from the invoice

1. **Upload the invoice PDF (DigiKey or Mouser):** every line is read straight from the invoice (part number, description, quantity, unit price, amount), so the merged Excel always matches what customs sees.
2. **Sort every line:** each part goes into a category from its description, with part-number patterns as backup. A part it can't sort gets one-click DigiKey and Mouser lookup links; pick its category once and the tool remembers it for that part number from then on (saved in your browser).
3. **Group and total:** number of lines, quantity and value per category. Pick how many lines the courier wants (6, 7, 10, 20 or any number). To fit, related categories are combined: same HSN first, then same family (for example all capacitors), then same class (passives, semiconductors, connectors and electromechanical parts). There is never an "Others" line: any part the tool can't sort must be given a category before the Excel can be downloaded. HSN codes can be shown on the merged lines with one tick.
4. **Download the merged Excel:** every original line on the left and the merged summary on the right, linked with live formulas. Each line is rounded to the cent the way invoices do, so the totals tie out exactly.

**Starting from an Excel instead?** Upload the BOM or supplier Excel (.xlsx, .xls, .csv), then click **Add invoice PDF**. The tool compares lines, quantity and value, lists anything missing, extra or different by line number, fills blank lines from the invoice, and offers to build from the invoice instead.

## Results

- 30–40 minutes cut to under 1 minute per shipment
- 12+ hours saved every month across 30–40 shipments
- Zero mismatches with the invoice: the summary is built from it, or checked against it line by line

## Privacy

Everything runs in your browser. Your files are never uploaded anywhere, and there's nothing to install or log into.

## Try it

Open the live link and click **Try a sample BOM** to see it work on 50 sample parts.

## Notes

- Invoice PDFs are read for DigiKey and Mouser. For other suppliers, upload their Excel; it is checked against its own subtotal row.
- When HSN codes are switched on, Mouser invoices supply each line's own HS code; otherwise a built-in category list is used.
- Freight shown on the invoice is not added to the merged Excel.

## Built with

Plain HTML and JavaScript, with [PDF.js](https://mozilla.github.io/pdf.js/) to read invoice PDFs, [SheetJS](https://sheetjs.com/) to read Excel files and [ExcelJS](https://github.com/exceljs/exceljs) to write them. All three are bundled into the single `index.html` file, so it also works offline.

---

Built by Hariharan · procurement & supply chain
