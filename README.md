 # Retail Analytics

Python scripts for generating interactive HTML retail analytics dashboards from transactional Excel datasets.

## Setup

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Expected Excel Columns

Both dashboard builders expect an `.xlsx` file containing the following columns:

- `InvoiceNo` – Unique invoice/order identifier
- `InvoiceDate` – Transaction timestamp/date
- `Quantity` – Units sold (negative values are treated as returns)
- `UnitPrice` – Price per unit
- `Description` – Product name/description
- `CustomerID` – Unique customer identifier
- `Country` – Customer country name (used for market share and choropleth maps)

## Usage

### Executive Dashboard (`dashboard_builder.py`)

```bash
python dashboard_builder.py \
  --input "Retail Data Set.xlsx" \
  --output "Retail_Analytics_Dashboard.html"
```

### Senior Executive Dashboard (`senior_dashboard_builder.py`)

Includes Revenue Bridge (Waterfall), Revenue Velocity & Rolling Averages, Seasonal Decomposition (when `>= 14` daily observations are available), Product Pareto, BCG Matrix, RFM Segments, Cohort Retention, and Global Revenue map.

```bash
python senior_dashboard_builder.py \
  --input "Retail Data Set.xlsx" \
  --output "Retail_Senior_Analytics_Dashboard.html"
```

Both `--input` and `--output` flags are optional and default to the filenames shown above.
