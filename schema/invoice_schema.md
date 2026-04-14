# Invoice JSON Schema

## Overview
This schema defines the required structure for all extracted invoice data. Every training example must conform to this schema exactly. All fields, including optional ones, must be present in every extracted JSON object.

## Required Fields

### `vendor` (string)
- **Description**: The name of the company or entity issuing the invoice.
- **Format**: Full legal company name or commonly used business name.
- **Example**: "Acme Corporation", "ABC Manufacturing Ltd."
- **When absent in source**: If no vendor name is clearly present, return `null`.

### `invoice_number` (string)
- **Description**: The unique identifier assigned to the invoice by the vendor.
- **Format**: As it appears in the document (may include prefix/suffix). Often in format "INV-2024-001" or similar.
- **Example**: "INV-2024-001", "2024/0542", "A00123456"
- **When absent in source**: Return `null` if invoice number cannot be identified.

### `date` (string, ISO 8601 YYYY-MM-DD format)
- **Description**: The invoice issuance date.
- **Format**: Must be YYYY-MM-DD format (e.g., "2024-03-15").
- **Example**: "2024-03-15"
- **When absent in source**: Return `null`.

### `due_date` (string or null, ISO 8601 YYYY-MM-DD format)
- **Description**: The payment due date for the invoice.
- **Format**: Must be YYYY-MM-DD format when present.
- **Example**: "2024-04-15"
- **When absent in source**: Return `null` (do NOT infer or calculate).

### `currency` (string, 3-letter ISO 4217 code)
- **Description**: The currency in which amounts are denominated.
- **Format**: 3-letter uppercase ISO code (USD, EUR, GBP, INR, JPY, CNY, AUD, etc.).
- **Example**: "USD", "EUR", "GBP"
- **When absent in source**: Return `null` only if impossible to determine. Default to "USD" only if amounts use $ symbol.

### `subtotal` (float)
- **Description**: The total of all line items before tax.
- **Format**: Numeric value with up to 2 decimal places. Must be a JSON number (not a string).
- **Example**: 1000.00, 500.50
- **When absent in source**: Return `null` (do NOT calculate). Only return a value if explicitly stated in document.

### `tax` (float or null)
- **Description**: The tax amount applied to the invoice (may include multiple tax types summed).
- **Format**: Numeric value with up to 2 decimal places, or `null`.
- **Example**: 100.00
- **When absent in source**: Return `null` (do NOT calculate using a tax rate; many invoices have no tax or tax is already included).

### `total` (float)
- **Description**: The grand total amount due (subtotal + tax, or final total if tax is included).
- **Format**: Numeric value with up to 2 decimal places. Must be a JSON number.
- **Example**: 1100.00
- **When absent in source**: Return `null` only if completely absent. This is the most critical field and should be extracted if any amount is present.

### `line_items` (array of objects)
- **Description**: List of individual items/services on the invoice.
- **Format**: Array of objects, each with fields: `description` (string), `quantity` (number), `unit_price` (float).
- **Structure per item**:
  - `description` (string): Name or description of the item/service. Return `null` if not present.
  - `quantity` (number): Quantity ordered/received. Must be a JSON number. Return `null` if not present.
  - `unit_price` (float): Price per unit. Must be a JSON number. Return `null` if not present.
- **Example**:
  ```json
  [
    {
      "description": "Consulting Services (40 hours)",
      "quantity": 40,
      "unit_price": 150.00
    },
    {
      "description": "License Fee",
      "quantity": 1,
      "unit_price": 500.00
    }
  ]
  ```
- **When absent in source**: Return empty array `[]` if no line items are present. Never omit this key.

## Complete Example

```json
{
  "vendor": "Tata Steel Limited",
  "invoice_number": "TS/2024/001245",
  "date": "2024-03-10",
  "due_date": "2024-04-10",
  "currency": "INR",
  "subtotal": 500000.00,
  "tax": 90000.00,
  "total": 590000.00,
  "line_items": [
    {
      "description": "Steel Coils 5mm (100 units)",
      "quantity": 100,
      "unit_price": 4500.00
    },
    {
      "description": "Delivery Charges",
      "quantity": 1,
      "unit_price": 2000.00
    }
  ]
}
```

## Schema Compliance Checklist

Before including any training example:
- [ ] All 8 top-level keys are present (vendor, invoice_number, date, due_date, currency, subtotal, tax, total, line_items).
- [ ] All numeric fields (subtotal, tax, total, quantity, unit_price) are JSON numbers, NOT strings.
- [ ] All date fields are in YYYY-MM-DD format (or null).
- [ ] Currency is a 3-letter ISO code or null.
- [ ] line_items is an array (possibly empty) of objects, each with description, quantity, unit_price.
- [ ] Optional fields absent in source are represented as `null`, never omitted.
- [ ] No trailing commas in JSON.
- [ ] JSON is valid and parseable by json.loads() in Python.
