---
name: cable-reel-return
description: >
  Generate a cable reel return/refund application form (退盘申请表).
  Reads a business order .xls/.xlsx file, extracts customer info (name, order date, items),
  and fills them into a Word template. Cable reel specs are left blank for manual entry.
  Trigger on: 退盘、收盘、退盘申请、电缆盘回收、收盘申请、cable reel return.
  Do not use for general document generation without order files, cable order placement,
  or inventory management.
when_to_use: >
  User needs a refund/return application form for cable reels (电缆盘退盘).
  - User provides or references a business order .xls/.xlsx file
  - User says 退盘、收盘、退盘申请、电缆盘回收、收盘申请
  - Auto-generate form from order data, then manually fill reel specs
---

# Cable Reel Return Form / 退盘申请表生成器

## Boundary

### Owns
- Generating a cable reel return/refund application Word document (.docx) from a business order Excel file
- Extracting customer info (name, date, items) from structured order data
- Filling the extracted data into a pre-defined Word template
- Leaving cable reel specifications (规格/数量) blank for manual entry after generation

### Does not own
- General document generation without an order file as input
- Cable order placement, procurement, or purchasing
- Inventory management or stock tracking
- Filling in cable reel specifications automatically (spec sheet / 电缆盘规格书填写)
- Generating forms for non-cable-reel scenarios

## Workflow

### Step 1: Accept input
1. Identify the business order .xls/.xlsx file path from the user's message.
2. If the user names a file but gives no path, search in `G:\01工作相关\01业务订单\2026年\MM\` by matching the filename.
3. If no file path is given, ask ONCE: "订单文件在哪？"
4. Confirm the target customer name and order date from the file before proceeding.

### Step 2: Run form generation

```bash
python "G:\python\Document_Generation\退盘申请表生成器\退盘申请表生成器.py" "<file-path>"
```

The script reads the Excel, extracts customer fields, and fills them into a Word template.

### Step 3: Deliver output

- Confirm to the user: "已生成：退盘申请表-{客户名}-{YYYYMMDD}.docx"
- The output file is saved in the script's directory (同目录下)
- Remind the user: "请打开填写电缆盘规格和数量" (cable reel specs left blank for manual entry)

## Output Contract

- **Required deliverable**: `.docx` file: `退盘申请表-{客户名}-{YYYYMMDD}.docx` in the script output directory
- **Auto-filled fields**: customer name, order date, item descriptions from the business order
- **Manually required**: cable reel specifications (规格) and quantities (数量) — left blank intentionally

## Reference Map

- `scripts/退盘申请表生成器.py` — Python script that reads .xls/.xlsx and generates the .docx form
  (Located at: `G:\python\Document_Generation\退盘申请表生成器\退盘申请表生成器.py`)
- `agents/interface.yaml` — display name, short description, default prompt

## Dependencies

- pandas, lxml, python-docx (installed system-wide)

## Failure Handling

| Situation | Handling |
|---|---|
| File not found at given path | Search in G:\01工作相关\01业务订单\2026年\MM\ by filename |
| No file path provided by user | Ask ONCE "订单文件在哪？" then run the script |
| Script or dependencies missing | Prompt user to check G:\python\Document_Generation\ and pip install deps |
| Excel format unsupported | Check file is .xls or .xlsx, ask user to convert if needed |
