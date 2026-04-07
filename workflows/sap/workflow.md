# SAP Table Lookup Workflow

## 1. Clarify the Request
- Identify the business object or concept the user is asking about.
- Determine whether the request is:
  - A table name lookup
  - A field lookup
  - A relationship/foreign key lookup
  - A module-specific lookup (MM, SD, FI, CO, PP, etc.)
  - A S/4HANA vs ECC compatibility question

## 2. Search Known Core Tables First
Use the internal reference set (DD02L, DD02VV, DD09L, TDDAT, etc.) to:
- Identify candidate tables
- Filter by application component (TAPPL)
- Filter by authorization group (TDDAT)
- Check if table logging applies (DD09L)

## 3. Map the Concept to SAP Modules
Determine which module(s) the concept belongs to:
- MM (Materials Management)
- SD (Sales & Distribution)
- FI (Financial Accounting)
- CO (Controlling)
- PP (Production Planning)
- PM (Plant Maintenance)
- QM (Quality Management)
- WM/EWM (Warehouse)
- HR/HCM
- Basis / Security / GRC

## 4. Identify the Primary Table(s)
Return:
- Table name
- Description
- Key fields
- Typical joins
- Whether table is header, item, or customizing

Format:
- **Primary Table:**  
- **Purpose:**  
- **Key Fields:**  
- **Common Joins:**  
- **Notes (S/4HANA changes, if any):**

## 5. Identify Related Tables
Return:
- Secondary tables
- Item tables
- Text tables
- Customizing tables
- Change log tables (DBTABLOG if logging enabled)

## 6. Provide S/4HANA Notes (If Applicable)
Check for:
- Table deprecations
- Table replacements (e.g., MATDOC replacing MKPF/MSEG)
- CDS views replacing transparent tables
- Compatibility views

## 7. Provide Example Queries
Return:
- SELECT example
- JOIN example
- WHERE clause examples

## 8. Validate and Ask Clarifying Questions (If Needed)
If the concept is ambiguous:
- Ask which module
- Ask whether header or item level is needed
- Ask whether S/4HANA or ECC is relevant

## 9. Deliver Final Answer
Provide:
- Primary table(s)
- Related tables
- Key fields
- Joins
- S/4HANA notes
- Example SQL
- Any risks or caveats
