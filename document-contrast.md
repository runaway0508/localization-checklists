# Document colour contrast: the numbers and how to fix a failing pair

WCAG 2.2, success criterion 1.4.3 (level AA):

- Normal text: contrast at least 4.5:1
- Large text (18 pt, or 14 pt bold): at least 3:1

ratio = (L1 + 0.05) / (L2 + 0.05), where L1 is the lighter colour's relative luminance.

Grey on white is where it often goes wrong:

| Text on #FFFFFF | Ratio | Normal text, AA |
|---|---|---|
| #777777 | 4.48:1 | fails |
| #767676 | 4.54:1 | passes |

Do not round 4.48 up to 4.5.

How to fix it:

1. Change the colour in the source file (Word, InDesign, Figma), then export the PDF again.
2. Change lightness first and keep the hue, so brand colours still look like themselves.
3. Contrast is one item. Tags, reading order, table headers and alt text need their own checks.

Source: https://www.w3.org/TR/WCAG22/

A free calculator that takes a list of colour pairs and suggests the nearest passing colour:

<https://manitools.pages.dev/tools/document-contrast-fix-calculator/?utm_source=github>
