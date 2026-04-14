# Purchase Order JSON Schema

## Overview
This schema defines the required structure for all extracted purchase order data. Every training example must conform to this schema exactly. All fields, including optional ones, must be present in every extracted JSON object.

## Required Fields

### `buyer` (string)
- **Description**: The name of the organization or individual placing the purchase order (the buyer).
- **Format**: Full legal company name or commonly used business name.
- **Example**: "Acme Manufacturing Inc.", "Global Retail Corp."
- **When absent in source**: Return `null`.

### `supplier` (string)
- **Description**: The name of the company or vendor from which goods/services are being purchased.
- **Format**: Full legal company name or commonly used business name.
- **Example**: "XYZ Supplies Ltd.", "Premium Parts Co."
- **When absent in source**: Return `null`.

### `po_number` (string)
- **Description**: The unique identifier assigned to this purchase order by the buyer organization.
- **Format**: As it appears in the document (may include prefix/suffix, e.g., "PO-2024-10567").
- **Example**: "PO-2024-10567", "2024/PO/001", "ORD2024001"
- **When absent in source**: Return `null`.

### `date` (string, ISO 8601 YYYY-MM-DD format)
- **Description**: The date the purchase order was created/issued.
- **Format**: Must be YYYY-MM-DD format (e.g., "2024-03-15").
- **Example**: "2024-03-15"
- **When absent in source**: Return `null`.

### `delivery_date` (string or null, ISO 8601 YYYY-MM-DD format)
- **Description**: The expected or required date for delivery of goods/services.
- **Format**: Must be YYYY-MM-DD format when present.
- **Example**: "2024-04-15"
- **When absent in source**: Return `null` (do NOT infer or calculate based on typical lead times).

### `currency` (string, 3-letter ISO 4217 code)
- **Description**: The currency in which all amounts in the purchase order are denominated.
- **Format**: 3-letter uppercase ISO code (USD, EUR, GBP, INR, JPY, CNY, AUD, etc.).
- **Example**: "USD", "EUR", "GBP"
- **When absent in source**: Return `null` only if impossible to determine. Default to "USD" only if amounts use $ symbol.

### `total` (float)
- **Description**: The total order value (sum of all items × their unit prices, including any taxes or fees if applicable).
- **Format**: Numeric value with up to 2 decimal places. Must be a JSON number (not a string).
- **Example**: 50000.00, 12500.99
- **When absent in source**: Return `null` if not explicitly present. Attempt to calculate from line items only if no total line appears in document.

### `items` (array of objects)
- **Description**: List of goods or services being ordered.
- **Format**: Array of objects, each with fields: `item_name` (string), `quantity` (number), `unit_price` (float).
- **Structure per item**:
  - `item_name` (string): Description or SKU of the item being ordered. Return `null` if not present.
  - `quantity` (number): Quantity to be supplied. Must be a JSON number. Return `null` if not present.
  - `unit_price` (float): Price per unit. Must be a JSON number. Return `null` if not present.
- **Example**:
  ```json
  [
    {
      "item_name": "Industrial Motor 5HP (Model X-500)",
      "quantity": 10,
      "unit_price": 2500.00
    },
    {
      "item_name": "Shipping & Handling",
      "quantity": 1,
      "unit_price": 500.00
    }
  ]
  ```
- **When absent in source**: Return empty array `[]` if no items are specified. Never omit this key.

## Complete Example

```json
{
  "buyer": "Global Manufacturing Co.",
  "supplier": "Premium Parts International",
  "po_number": "PO-2024-005432",
  "date": "2024-03-01",
  "delivery_date": "2024-04-01",
  "currency": "USD",
  "total": 125000.00,
  "items": [
    {
      "item_name": "CNC Machining Center (VMC-2100)",
      "quantity": 2,
      "unit_price": 50000.00
    },
    {
      "item_name": "Installation and Training",
      "quantity": 1,
      "unit_price": 5000.00
    },
    {
      "item_name": "Extended Warranty (5 years)",
      "quantity": 2,
      "unit_price": 10000.00
    }
  ]
}
```

## Schema Compliance Checklist

Before including any training example:
- [ ] All 8 top-level keys are present (buyer, supplier, po_number, date, delivery_date, currency, total, items).
- [ ] All numeric fields (total, quantity, unit_price) are JSON numbers, NOT strings.
- [ ] All date fields are in YYYY-MM-DD format (or null).
- [ ] Currency is a 3-letter ISO code or null.
- [ ] items is an array (possibly empty) of objects, each with item_name, quantity, unit_price.
- [ ] Optional fields absent in source are represented as `null`, never omitted.
- [ ] No trailing commas in JSON.
- [ ] JSON is valid and parseable by json.loads() in Python.

## Key Differences from Invoice Schema

- Uses `buyer` and `supplier` instead of `vendor` (POs have two parties; invoices have one issuer).
- Uses `items` instead of `line_items` (naming convention for POs).
- Uses `po_number` instead of `invoice_number`.
- Uses `delivery_date` instead of `due_date` (semantic difference: delivery vs. payment).
- Does NOT include `subtotal` and `tax` fields (PO totals are simpler; tax may be added later when invoice is issued).
- `total` is the only monetary aggregation.
