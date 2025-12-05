# Register Templates

Starter CSV templates for Supplier Qualification Register (SQR) and Material Requisition Form (MRF) tracking.

## Files
- `SQR_register_template.csv` — sample supplier qualification entries with certification, HSE, and financial checkpoints.
- `MRF_header_register_template.csv` — example requisition headers covering scope, approvals, and logistics data.
- `MRF_line_items_template.csv` — representative line items linked to the header records.

## Regenerating the templates
Run the helper script to refresh the CSVs with dates relative to today:

```bash
python Templates/generate_register_templates.py
```

If `pandas` is available it will be used to build the CSVs; otherwise Python's built-in `csv` module is used.
