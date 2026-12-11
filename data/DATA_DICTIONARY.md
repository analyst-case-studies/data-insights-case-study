# Data dictionary

All data is synthetic. Names of companies, carriers, items and accounts are fictional. Timestamps are local DC time. The extract was taken at 6:00 AM on Monday, November 30, 2026.

The DCs are closed on Sundays.

## order_line.csv

One row per customer order line. These lines come from a sample of customer accounts (the accounts in `customer.csv`), not from every account the network serves. Use them for rates, patterns and comparisons. If you estimate total value, use the sales-dollar assumption in the README and say how you scaled.

| Column | Type | Description |
| --- | --- | --- |
| order_id | integer | Customer order number |
| line_id | integer | Line number within the order. `order_id` and `line_id` together identify a line. |
| customer_id | integer | Ordering account. Joins to `customer.csv`. |
| item_id | integer | Item ordered. Joins to `item.csv`. |
| dc_id | integer | DC that fills the order. Joins to `dc.csv`. |
| order_ts | timestamp | When the order was placed |
| promised_ts | timestamp | Delivery time promised to the customer |
| qty_ordered | integer | Units ordered |
| unit_price | decimal | Price per unit charged to the customer, in US dollars |

## shipment.csv

One row per shipment. A line can ship in more than one shipment, or not at all.

| Column | Type | Description |
| --- | --- | --- |
| shipment_id | integer | Shipment identifier, meant to be unique |
| order_id, line_id | integer | The order line this shipment fills. Joins to `order_line.csv`. |
| carrier_id | integer | Carrier that delivered it. Joins to `carrier.csv`. |
| ship_ts | timestamp | When the shipment left the DC |
| delivered_ts | timestamp | When the carrier recorded delivery. Empty if not delivered by the time of the extract. |
| qty_shipped | integer | Units in this shipment |
| freight_cost | decimal | Carrier charge for this shipment, in US dollars |

## labor_daily.csv

One row per DC, work date and shift. Unlike the order data, this covers **all** work in the building, so its volumes will not match the sampled order lines.

| Column | Type | Description |
| --- | --- | --- |
| dc_id | integer | Joins to `dc.csv` |
| work_date | date | Work date |
| shift | text | `Day` or `Night` |
| headcount | integer | Associates scheduled on the shift |
| regular_hours | decimal | Regular hours worked |
| overtime_hours | decimal | Overtime hours worked |
| lines_picked | integer | Order lines picked in the building on that shift |

## inventory_weekly.csv

Units on hand at the start of each Monday, for each DC and item.

| Column | Type | Description |
| --- | --- | --- |
| snapshot_date | date | Monday of the snapshot |
| dc_id | integer | Joins to `dc.csv` |
| item_id | integer | Joins to `item.csv` |
| on_hand_units | integer | Units on hand and available to pick |

## item.csv

| Column | Type | Description |
| --- | --- | --- |
| item_id | integer | Item identifier |
| item_name | text | Item description |
| therapeutic_class | text | Therapeutic class |
| is_controlled | 0 or 1 | 1 if the item is a controlled substance |
| is_cold_chain | 0 or 1 | 1 if the item must be kept refrigerated in storage and transit |
| unit_cost | decimal | Distributor's cost per unit, in US dollars |
| unit_price | decimal | List price per unit to customers, in US dollars |

## customer.csv

| Column | Type | Description |
| --- | --- | --- |
| customer_id | integer | Account identifier |
| customer_type | text | Hospital, Retail pharmacy, Clinic or Long-term care |
| state | text | US state |
| home_dc_id | integer | DC that normally serves the account |

## carrier.csv

| Column | Type | Description |
| --- | --- | --- |
| carrier_id | integer | Carrier identifier |
| carrier_name | text | Carrier name (fictional) |
| mode | text | Parcel, LTL (less than truckload), Courier or Private fleet |

## dc.csv

| Column | Type | Description |
| --- | --- | --- |
| dc_id | integer | DC identifier |
| dc_name | text | DC name |
| region | text | Region served |
