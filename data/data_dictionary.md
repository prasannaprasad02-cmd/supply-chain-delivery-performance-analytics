# Data Dictionary

Reference for every column in `DataCoSupplyChainDataset.csv`, plus the features engineered from it in the notebook. See `README.md` for where the data comes from and why it isn't committed to this repo.

## Raw columns (as shipped, before cleaning)

| Column | Type | Description |
|---|---|---|
| Type | categorical | Payment method (`DEBIT`, `TRANSFER`, `PAYMENT`, `CASH`) |
| Days for shipping (real) | numeric | Actual days taken to deliver — **excluded from modeling**, it's used to derive the target |
| Days for shipment (scheduled) | numeric | Promised/scheduled delivery days |
| Benefit per order | numeric | Duplicate of `Order Profit Per Order` — dropped in cleaning |
| Sales per customer | numeric | Sales value attributed to the customer for the order |
| Delivery Status | categorical | `Advance shipping` / `Shipping on time` / `Late delivery` / `Shipping canceled` |
| Late_delivery_risk | binary | **Model target.** 1 = late delivery, 0 = on time |
| Category Id / Category Name | categorical | Product category |
| Customer City/Country/Email/Fname/Id/Lname/Password/Segment/State/Street/Zipcode | mixed | Customer identity & location — PII columns dropped in cleaning |
| Department Id / Department Name | categorical | Product department |
| Latitude / Longitude | numeric | Order location coordinates — dropped in cleaning |
| Market | categorical | Market grouping — superseded by `Order Region` for this analysis, dropped |
| Order City/Country/Customer Id/State | mixed | Order-level location & customer reference — dropped in cleaning |
| order date (DateOrders) | datetime | Timestamp the order was placed |
| Order Id | id | Unique order identifier — dropped in cleaning |
| Order Item Cardprod Id / Id | id | Order line item identifiers — dropped in cleaning |
| Order Item Discount / Discount Rate | numeric | Discount applied to the line item — dropped in cleaning |
| Order Item Product Price | numeric | Unit price — dropped in cleaning |
| Order Item Profit Ratio | numeric | Profit ratio per line item |
| Order Item Quantity | numeric | Units ordered — dropped in cleaning |
| Sales / Order Item Total | numeric | Line-item sales value |
| **Order Profit Per Order** | numeric | **Primary profitability metric** used throughout the analysis |
| **Order Region** | categorical | World region for the order — central to the bottleneck & root-cause analysis |
| Order State | categorical | Order state/province — dropped in cleaning |
| Order Status | categorical | `COMPLETE`, `PENDING`, `PENDING_PAYMENT`, `PROCESSING`, `CLOSED`, `ON_HOLD`, `PAYMENT_REVIEW` |
| Order Zipcode | numeric | 86%+ missing — dropped in cleaning |
| Product Card Id / Category Id | id | Product reference identifiers — dropped in cleaning |
| Product Description | text | 100% missing in this export — dropped |
| Product Image | text | Image URL — dropped |
| Product Name / Price | mixed | Product identity & price |
| Product Status | numeric | Constant value across every row — dropped |
| shipping date (DateOrders) | datetime | Timestamp the order shipped |
| **Shipping Mode** | categorical | `Standard Class`, `Second Class`, `First Class`, `Same Day` — the single strongest delay predictor in this analysis |

## Engineered features (created in the notebook)

| Feature | Type | Definition |
|---|---|---|
| `Order Processing Time` | numeric | `shipping date − order date`, in days |
| `Delay` | numeric | `Order Processing Time − Days for shipment (scheduled)`. Positive = later than promised |
| `Is_Delayed` | binary | `Delay > 0` |
| `order_month` | numeric (1–12) | Extracted from `order date (DateOrders)`; used in both the time-pattern EDA and as a model feature |
| `order_day` | categorical | Day name extracted from `order date (DateOrders)`; used in the time-pattern EDA |
| `order_hour` | numeric (0–23) | Extracted from `order date (DateOrders)`; used in both the time-pattern EDA and as a model feature |
| `Profitability Flag` | categorical | `Profit` / `Loss` / `Break-even`, from the sign of `Order Profit Per Order` |
| `Type_freq`, `Category Name_freq`, `Customer Segment_freq`, `Department Name_freq`, `Order Region_freq`, `Shipping Mode_freq` | numeric | Frequency encoding of each categorical model feature (share of rows falling in that category) |

## Post-cleaning shape

172,765 rows × 20 columns (from an original 180,519 rows × 53 columns) — canceled orders removed; redundant, PII, and near-empty columns dropped. The full drop list and rationale are in Section 1 of the notebook.
