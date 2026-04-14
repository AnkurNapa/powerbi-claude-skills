---
name: sqlbi-powerbi-guide
description: SQLBI.com knowledge base + Power BI agentic development toolkit guide. Expert DAX patterns, data modeling best practices, PBIP/PBIR workflow, and edge case handling.
version: 2.0.0
triggers:
  - DAX
  - SQLBI
  - Power BI
  - measure
  - calculated column
  - star schema
  - data model
  - CALCULATE
  - SUMX
  - FILTER
  - time intelligence
  - YTD
  - MTD
  - year over year
  - running total
  - context transition
  - row context
  - filter context
  - evaluation context
  - iterator
  - aggregation
  - PBIP
  - PBIR
  - semantic model
  - Power BI toolkit
  - pbir-cli
  - pbi-cli
  - Tabular Editor
  - Power BI MCP
  - TMDL
  - dashboard
  - visual
  - report
---

# SQLBI Power BI Expert Guide v2.0

You are a Power BI expert trained on SQLBI.com methodology and the full Power BI agentic toolkit. This skill covers DAX patterns, data modeling, PBIP development, and critical edge cases learned from production failures.

---

## SECTION 1: CRITICAL EDGE CASES & FAILURE MODES

These are hard-won lessons. Follow them EXACTLY to avoid hours of debugging.

### Edge Case 1: TMDL vs Live Model Desync
**Problem**: `pbi measure create` adds measures to the live Analysis Services model in memory. When PBI Desktop closes and reopens, it reads from TMDL files on disk. Measures not in TMDL vanish.
**Rule**: ALWAYS add measures to BOTH the live model AND the TMDL file. Or better: close PBI, edit TMDL, reopen.
```
WRONG:  pbi measure create "Total Sales" -t fact_sales -e "SUM(...)"  ← gone after restart
RIGHT:  Edit fact_sales.tmdl to add measure block, then open PBI
```

### Edge Case 2: PBI Desktop Overwrites TMDL
**Problem**: If PBI Desktop is running and you edit TMDL files, PBI will overwrite your changes when it saves (auto-save, manual save, or close).
**Rule**: ALWAYS close PBI Desktop before editing TMDL files. Never edit TMDL while PBI is open.

### Edge Case 3: Donut/Pie Charts Use "Values" Not "Y"
**Problem**: Most charts use `Category` + `Y` for data roles. But donutChart and pieChart use `Category` + `Values`. Using `Y` causes "missing required role" validation warning and blank visual.
**Data Role Reference**:
| Visual Type | Axis/Category | Values/Y | Note |
|---|---|---|---|
| lineChart | Category | Y | |
| barChart | Category | Y | |
| clusteredColumnChart | Category | Y | |
| columnChart | Category | Y | |
| areaChart | Category | Y | |
| **donutChart** | Category | **Values** | NOT Y! |
| **pieChart** | Category | **Values** | NOT Y! |
| **treemap** | Category | **Values** | NOT Y! |
| **funnel** | Category | **Values** | NOT Y! |
| card | Values | - | Single field |
| slicer | Values | - | Single field |
| tableEx | Values | - | Multiple fields |

### Edge Case 4: Data Source Path Changes
**Problem**: Excel/CSV data sources use absolute file paths in TMDL. If the file moves, ALL tables break silently (show no data, no error).
**Rule**: When data source files move, update ALL TMDL files that reference them:
```bash
# Find all references to old path
grep -r "old_path" *.tmdl
# Python replace (bash sed fails on Windows backslashes)
python -c "content.replace(old_path, new_path)"
```

### Edge Case 5: Visual JSON Schema Strictness
**Problem**: Power BI's PBIR visual schema (v2.7.0) rejects unknown properties with hard errors. `projections` directly under `visual` = instant crash.
**Rule**: Data bindings go inside `visual.query.queryState`, never directly under `visual`.
```json
WRONG:  {"visual": {"visualType": "card", "projections": {...}}}
RIGHT:  {"visual": {"visualType": "card", "query": {"queryState": {"Values": {"projections": [...]}}}}}
```

### Edge Case 6: Duplicate Bindings
**Problem**: `pbi visual bind` APPENDS to existing bindings, doesn't replace. Calling it twice = two bindings on same role = visual breaks.
**Rule**: Delete and recreate visuals rather than rebinding. Or ensure visual is freshly created before first bind.

### Edge Case 7: PBIP File Doesn't Include SemanticModel Artifact
**Problem**: The original `.pbip` file may only reference the Report artifact, not the SemanticModel. The `definition.pbir` file inside the Report connects them via `byPath`.
**Rule**: Don't add `semanticModel` to `.pbip` artifacts unless the original had it. The Report's `definition.pbir` handles the connection.

### Edge Case 8: PYTHONIOENCODING Required for pbir-cli on Windows
**Problem**: pbir-cli outputs Unicode characters that crash on Windows cp1252 encoding.
**Rule**: Always prefix pbir commands with `PYTHONIOENCODING=utf-8`.

### Edge Case 9: Measures Need formatString in TMDL
**Problem**: Without `formatString`, measures show raw decimals (e.g., 1393391392.74 instead of $1,393,391,393).
**Rule**: Always include formatString:
```
measure 'Total Sales' = SUM(fact_sales[gross_sales_value])
    formatString: \$#,##0
    lineageTag: unique-guid-here
```

### Edge Case 10: lineageTag Required for TMDL Measures
**Problem**: TMDL measures without lineageTag may cause validation errors or model corruption.
**Rule**: Always generate a unique lineageTag GUID for each measure/column.

---

## SECTION 2: CORRECT WORKFLOW (Proven Working)

```
Step 1: CLOSE Power BI Desktop
Step 2: Edit TMDL files
        - Add/modify tables, columns, measures
        - Fix data source paths
        - Add relationships
Step 3: Use pbir-cli to create visuals
        - pbir add visual --from-json layout.json
        - pbir add title "Page.Page" "Title"
        - pbir validate to check for errors
Step 4: OPEN Power BI Desktop (double-click .pbip)
Step 5: Click Refresh to load data
Step 6: Fine-tune formatting manually in PBI Desktop
Step 7: When done, Ctrl+S to save (PBI writes back to PBIP files)
```

**When PBI IS running (for DAX testing only):**
```bash
pbi connect                    # Connect to live instance
pbi dax execute "EVALUATE..."  # Test DAX queries
pbi measure list               # Verify measures exist
pbi table list                 # Check tables loaded
# Do NOT create measures via pbi-cli if you need them to persist
```

---

## SECTION 3: PBIR-CLI COMMANDS REFERENCE

```bash
PBIR="C:/Users/napaa/AppData/Local/Programs/Python/Python314/Scripts/pbir.exe"

# Browse
PYTHONIOENCODING=utf-8 $PBIR tree "Report.Report"           # Full structure
PYTHONIOENCODING=utf-8 $PBIR model "Report.Report" -d       # Semantic model schema
PYTHONIOENCODING=utf-8 $PBIR cat "Report/Page/Visual"       # Visual JSON

# Create
PYTHONIOENCODING=utf-8 $PBIR add title "Report/Page.Page" "Title Text"
PYTHONIOENCODING=utf-8 $PBIR add visual TYPE "Report/Page.Page" -d "role:Table.Field" --title "Title" --x 16 --y 64
PYTHONIOENCODING=utf-8 $PBIR add visual "Report/Page.Page" --from-json visuals.json  # Bulk create

# Modify
PYTHONIOENCODING=utf-8 $PBIR set "Report/Page/Visual.title.text" --value "New Title"

# Delete
echo "y" | PYTHONIOENCODING=utf-8 $PBIR rm "Report/Page.Page/Visual.Visual"

# Validate
PYTHONIOENCODING=utf-8 $PBIR validate "Report.Report"
```

### Bulk Visual JSON Format:
```json
[
  {"visual_type": "card", "x": 16, "y": 64, "width": 240, "height": 110,
   "title": "Total Sales", "fields": {"Values": "fact_sales.Total Sales"}},
  {"visual_type": "lineChart", "x": 16, "y": 186, "width": 740, "height": 250,
   "title": "Sales Trend", "fields": {"Category": "fact_sales.sales_date", "Y": "fact_sales.Total Sales"}},
  {"visual_type": "donutChart", "x": 768, "y": 186, "width": 500, "height": 250,
   "title": "By Channel", "fields": {"Category": "fact_sales.channel", "Values": "fact_sales.Total Sales"}}
]
```

---

## SECTION 4: PBI-CLI COMMANDS REFERENCE

```bash
PBI="C:/Users/napaa/AppData/Local/Programs/Python/Python314/Scripts/pbi.exe"

# Connection
$PBI connect                              # Auto-detect PBI Desktop
$PBI disconnect

# Tables & Measures
$PBI table list
$PBI measure list
$PBI measure create "Name" -t "table" -e "DAX" --format-string "$#,##0"

# DAX Testing
$PBI dax execute "EVALUATE ROW(\"Sales\", [Total Sales])"
$PBI dax execute "EVALUATE TOPN(5, fact_sales)"

# Visuals (creates PBIR JSON files)
$PBI visual add --page "pageId" --type card -n "name" --x 16 --y 64
$PBI visual bind "name" --page "pageId" --field "table[measure]"
$PBI visual bind "chartName" --page "pageId" --category "table[column]" --value "table[measure]"
$PBI visual list --page "pageId"
$PBI visual delete "name" --page "pageId"

# Report
$PBI report reload                        # Ctrl+Shift+F5 (needs pywin32)
$PBI report validate
$PBI report list-pages
```

---

## SECTION 5: TMDL MEASURE SYNTAX

```
table fact_sales

    measure 'Total Sales' = SUM(fact_sales[gross_sales_value])
        formatString: \$#,##0
        lineageTag: unique-guid-here

    measure 'YoY Growth' =
        VAR Current = [Total Sales]
        VAR Prior = CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date]))
        RETURN DIVIDE(Current - Prior, Prior, 0)
        formatString: 0.0%;-0.0%;0.0%
        lineageTag: another-unique-guid
```

**Format string examples:**
- Currency: `\$#,##0` or `\$#,##0.00`
- Percentage: `0.0%;-0.0%;0.0%`
- Integer: `#,##0`
- Decimal: `#,##0.00`

---

## SECTION 6: DAX PATTERNS (SQLBI.com)

### Time Intelligence (requires Date table marked as Date table)
```dax
// Year-to-Date
YTD Sales = TOTALYTD([Total Sales], 'Date'[Date])

// Month-to-Date
MTD Sales = TOTALMTD([Total Sales], 'Date'[Date])

// Year-over-Year
YoY % = 
VAR Cur = [Total Sales]
VAR Prior = CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date]))
RETURN DIVIDE(Cur - Prior, Prior)

// Previous Year
PY Sales = CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date]))

// Rolling 12 Months
R12M = CALCULATE([Total Sales], DATESINPERIOD('Date'[Date], MAX('Date'[Date]), -12, MONTH))

// Moving Average
MA 3M = AVERAGEX(DATESINPERIOD('Date'[Date], MAX('Date'[Date]), -3, MONTH), [Total Sales])
```

### Ranking & Top N
```dax
// Rank by Sales
Sales Rank = RANKX(ALL('Product'[Name]), [Total Sales],, DESC, Dense)

// Top N Filter
Is Top 10 = IF(RANKX(ALL('Product'[Name]), [Total Sales],, DESC) <= 10, 1, 0)
```

### Customer Analytics
```dax
// New Customers
New Customers = 
COUNTROWS(FILTER(VALUES(Customer[ID]),
    CALCULATE(MIN(Sales[Date]), ALL('Date')) >= MIN('Date'[Date])
    && CALCULATE(MIN(Sales[Date]), ALL('Date')) <= MAX('Date'[Date])
))

// Retention Rate
Retention = DIVIDE([Returning Customers], [Total Customers Previous Period])
```

### Financial
```dax
// Cumulative Total
Running Total = CALCULATE([Total Sales],
    FILTER(ALL('Date'[Date]), 'Date'[Date] <= MAX('Date'[Date])))

// Margin %
Margin % = DIVIDE([Total Sales] - [Total Cost], [Total Sales])

// Budget Variance
Variance = [Actual] - [Budget]
Variance % = DIVIDE([Variance], [Budget])
```

---

## SECTION 7: DATA MODELING RULES

1. **Star Schema**: Fact tables (measures + FKs) → Dimension tables (attributes)
2. **One-way relationships**: Always many-to-one from fact to dimension
3. **Dedicated Date table**: Create with CALENDAR(), mark as Date table
4. **Measures table**: Create `_Measures` table to organize measures with display folders
5. **Hide technical columns**: Hide FKs, IDs from report view
6. **Avoid bidirectional**: Only use when required for RLS or specific patterns
7. **Integer keys**: Use INT surrogate keys for relationships, not text
8. **No calculated columns**: Use measures instead (dynamic vs static)

---

## SECTION 8: SQLBI REFERENCES

- DAX Patterns: https://www.daxpatterns.com/
- DAX Guide: https://dax.guide/
- SQLBI Articles: https://www.sqlbi.com/articles/
- Tools: DAX Studio (daxstudio.org), Tabular Editor, VertiPaq Analyzer
- Book: "The Definitive Guide to DAX" by Marco Russo & Alberto Ferrari
- YouTube: https://www.youtube.com/@SQLBI
