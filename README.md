# Merged Excel Builder

A free browser tool that turns a long BOM or supplier invoice Excel into the short, category-wise summary a courier asks for before an electronics shipment goes out.

**Live tool:** https://hariharanb528-hue.github.io/Merged_Excel_Builder/

## The problem

An electronics order can have hundreds of different parts. Before shipping, the courier wants a merged sheet with one line per component category (capacitors, resistors, ICs, connectors…) showing the number of lines, total quantity and total value. Doing it by hand means tagging every line, adding up each category and checking that the totals still match the invoice.

## What it does

1. **Reads the file:** finds the part number, description, quantity and price columns, whatever the supplier calls them (.xlsx, .xls or .csv).
2. **Sorts every line:** puts each part in a category from its description, with part-number patterns as backup. Lines it can't sort are shown so you can pick a category.
3. **Groups and totals:** number of lines, quantity and value per category, kept within a line limit you set.
4. **Writes the Excel:** every original line on the left and the merged summary on the right, linked with live formulas so both sides always match.
5. **Checks against the invoice:** add the supplier's invoice PDF and every line, quantity and price is compared with the Excel, so nothing goes to the courier with a missing line or wrong total. You can also build the merged Excel straight from the invoice PDF.
## Privacy

Everything runs in your browser. Your file is never uploaded anywhere, and there's nothing to install or log into.

## Try it

Open the live link and click **Try a sample BOM** to see it work on 50 sample parts.

## Built with

Plain HTML and JavaScript, [SheetJS](https://sheetjs.com/) to read Excel files and [ExcelJS](https://github.com/exceljs/exceljs) to write them. Both libraries are bundled into the single `index.html` file.

---

Built by Hariharan · procurement & supply chain
