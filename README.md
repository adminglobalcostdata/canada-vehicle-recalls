# Canada Vehicle Recalls 1975-2026: 147,328 rows

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-1f6feb)](https://apify.com/phonic_lily/canada-vehicle-recalls) ![Licence](https://img.shields.io/badge/licence-Open_Government_Licence_Canada-blue) ![Records](https://img.shields.io/badge/records-146%2C932-green)

Search 147,328 rows of the Transport Canada Vehicle Recalls Database (18,044 recalls, 1975 to October 2026): make, model, model year, category, defective system, notification type, units affected and the recall description. Embedded data, no scraping, pay per record.

## What you get
- **146,932 records**, each carrying its own `license` and `attribution` fields, ready to republish with the required credit.
- A **100-record free sample** in this repository: [`sample.jsonl`](sample.jsonl) and [`sample.csv`](sample.csv) (opens as a table on GitHub).
- The **full dataset** as a filterable API (JSON, CSV, Excel), no scraping, no login: [Canada Vehicle Recalls 1975-2026: 147,328 rows on Apify](https://apify.com/phonic_lily/canada-vehicle-recalls).

## One record
```json
{
  "recall_row_id": "1975003-01",
  "recall_number": "1975003",
  "recall_date": "1975-01-22",
  "manufacturer_recall_number": null,
  "category": "Truck - Med. & H.D.",
  "make": "DODGE",
  "model": "LT1000",
  "model_year": 1973,
  "units_affected": 332,
  "system_type": "Suspension",
  "notification_type": "Safety Mfr",
  "comment": "On certain vehicles, the axle housing wall thickness at the journal radius, adjacent to the spindle friction weld joint, may not be sufficient to ensure a fatigue life equivalent to the expected mileage life of the involved vehicles. Housing failure through this section can result in the dual wheel assembly disengaging from the vehicle, resulting in a hazard to other traffic."
}
```

## Quick start
Python:
```python
from apify_client import ApifyClient
client = ApifyClient('<YOUR_APIFY_TOKEN>')
run = client.actor('phonic_lily/canada-vehicle-recalls').call(run_input={'maxResults': 10})
for item in client.dataset(run['defaultDatasetId']).iterate_items():
    print(item)
```
Or from the command line:
```bash
curl -X POST 'https://api.apify.com/v2/acts/phonic_lily~canada-vehicle-recalls/run-sync-get-dataset-items?token=<YOUR_APIFY_TOKEN>' \
  -H 'Content-Type: application/json' -d '{"maxResults": 10}'
```
Pricing is pay-per-record on Apify (see the Actor page); the sample here is free.

## Fields
| Field | Description |
|---|---|
| `recall_row_id` | Stable row id: recall number + rank within the recall. |
| `recall_number` | Transport Canada recall number. |
| `recall_date` | Recall date (YYYY-MM-DD). |
| `manufacturer_recall_number` | Manufacturer recall number, null if none. |
| `category` | Vehicle category. |
| `make` | Make. |
| `model` | Model. |
| `model_year` | Model year, null if not entered. |
| `units_affected` | Units affected as reported, null if not entered. |
| `system_type` | Defective system, null if not entered. |
| `notification_type` | Notification type, null if not entered. |
| `comment` | Recall description (English), null if none. |

## Data, licence and attribution
Transport Canada, Vehicle Recalls Database, Open Government portal dataset 1ec92326-47ef-4110-b7ca-959fab03f96d (https://open.canada.ca/data/en/dataset/1ec92326-47ef-4110-b7ca-959fab03f96d), monthly full extract https://opendatatc.tc.canada.ca/vrdb_full_monthly.csv, licence Open Government Licence - Canada (https://open.canada.ca/en/open-government-licence-canada). One row per recall x make x model x model year, as in the source; recall_row_id is recall_number plus the row rank within the recall. English fields only. Units affected equal to 0 in the source and model year 0 are returned as null (not entered). 'Not Entered' system and notification types are null. This is not an official Transport Canada service and does not imply endorsement.

**Licence:** Open Government Licence - Canada (version 2.0)

**Attribution:** Contains information licensed under the Open Government Licence - Canada. Source: Transport Canada, Vehicle Recalls Database.

Snapshot date: 2026-11-22. Empty values are `null`, never 0.

## Cite this dataset
GitHub's *Cite this repository* button reads [`CITATION.cff`](CITATION.cff).

## Feedback
Found an error or want a field added? Open an issue in this repository.

## More open data APIs

Part of the [open data APIs catalogue](https://github.com/adminglobalcostdata/open-data-apis): all datasets by theme, with free samples. Fields, extract and FAQ for this dataset: [adminglobalcostdata.github.io/datasets/canada-vehicle-recalls.html](https://adminglobalcostdata.github.io/datasets/canada-vehicle-recalls.html).

Same theme:
- [FDA Recalls: 88,112 drug, food and device recalls](https://github.com/adminglobalcostdata/fda-product-recalls)
- [FDA Drug NDC Directory: 138,262 US drug products](https://github.com/adminglobalcostdata/fda-drug-ndc-directory)
- [FDA Device 510(k) & PMA: 233,950 clearances](https://github.com/adminglobalcostdata/fda-device-510k-and-pma)
- [France Medicines BDPM: 15,845 drugs, prices, generics](https://github.com/adminglobalcostdata/france-medicines-bdpm)
- [France Product Recalls RappelConso: 19,216 notices](https://github.com/adminglobalcostdata/france-product-recalls-rappelconso)
- [Canada Pesticide Products: 84,741 records, ARLA PPID](https://github.com/adminglobalcostdata/canada-pesticide-products)
