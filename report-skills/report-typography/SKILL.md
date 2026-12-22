---
name: report-typography
description: Apply or audit the Lora and Inter typography of a Wisdom agent report. Use for report headings, findings, metadata, numeric tables and chart labels while preserving the underlying analysis.
---

# Report typography

## Establish the hierarchy
Start with the 1440 px desktop design. Keep narrative text in a centered column around 640 px wide. Allow wider tables to scroll locally on small screens. Preserve the report's wording, precision and comparison period during a typography pass.

## Set the type scale
Use these desktop sizes in CSS pixels. Use relative units for implementation so text can scale.

- Report title — Lora 600, 40/46. Use one H1 for the report name.
- Section headline — Lora 600, 28/33. Use H2 for a conclusion readers can scan.
- Finding or chart title — Inter 600, 16/23. Keep the subject and key number together.
- Explanation — Inter 400, 15/21.5. Keep supporting context directly below its finding.
- Metadata — Inter 400, 14/20. Place the period or comparison 8 px below its heading.
- Table — Inter 500 for headers and 400 for cells, 14/20.
- Caption, chart label or source — Inter 400, 13/19. Use 500 for links and emphasized values.

## Keep the page readable
Use #202124 for primary type and #6B6B6B for secondary text on white. Fall back to Georgia and system sans-serif. Balance short headings, wrap explanations naturally and avoid fixed heights. At phone widths start with 32/38 and 24/29 for the two serif levels. Keep body sizes stable.

## Make comparisons easy
Use tabular lining figures for numeric columns and consistent decimal places within each metric. Preserve signs, units and denominators. Keep a number with its unit using a nonbreaking space. Align wrapped text to the finding title, leaving a separate gutter for its marker.

## Check the result
Inspect at 1440 px, 375 px and 200% zoom. Check long names, negative percentages, empty cells and wrapped dates. Verify that no content clips, reading order follows heading levels and normal text has at least 4.5 to 1 contrast. When auditing, list the affected role, measured mismatch and correction.
