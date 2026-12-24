# EaseMyTrip Hotel Scraper: Python & JavaScript examples

Download hotel prices, discounts and availability on EaseMyTrip for any city, area or landmark and any travel dates as JSON, CSV or Excel.

These examples use the [EaseMyTrip Hotel Scraper](https://apify.com/knagymate/easemytrip-hotel-scraper), a hosted Actor on Apify. You need a free Apify account and an API token; you don't have to host anything. The repository holds client examples only, the Actor itself runs on Apify.

> **Disclosure:** I am the author and maintainer of this Actor. This project is independent and is not affiliated with or endorsed by EaseMyTrip.

## What you get

- Price per night, taxes per night and total price of the stay
- Crossed-out price and discount
- Free cancellation with its deadline, and the cancellation policy
- Star rating, guest rating and number of reviews, where EaseMyTrip shows them
- Room type, meal plan and amenities
- Address, coordinates and, for area and landmark searches, the distance

All fields are described in [FIELDS.md](FIELDS.md). [sample/sample.csv](sample/sample.csv) has 60 real rows.

## Who it is for

- **Hotels and revenue managers:** follow the rates of nearby hotels for the dates that matter to you
- **Travel agencies and tour operators:** find hotels with free cancellation for a trip
- **Market research:** compare prices, star classes and supply by city or area
- **Travel apps and deal sites:** fill comparison pages and deal lists with current prices

## Quick start

Set your token first. You find it in the [Apify Console](https://console.apify.com/settings/integrations).

```bash
export APIFY_TOKEN=your_token
```

### Python

Needs Python 3.10 or newer: `apify-client` 3 doesn't install on older versions, such as the Python 3.9 that comes with macOS.

```bash
cd examples
pip install -r requirements.txt
python quickstart.py
```

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

run_input = {
    "search": "Goa",
    "maxItems": 20
}

# max_total_charge_usd stops the run before it can cost more than this.
run = client.actor("knagymate/easemytrip-hotel-scraper").call(run_input=run_input, max_total_charge_usd=Decimal("0.50"))

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item.get("name"), item.get("pricePerNightWithTaxes"), item.get("priceCurrency"))

print("Dataset ID for to_csv.py:", run.default_dataset_id)
```

### JavaScript

```bash
cd examples
npm install
node quickstart.js
```

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const input = {
  search: "Goa",
  maxItems: 20
};

// maxTotalChargeUsd stops the run before it can cost more than this.
const run = await client.actor('knagymate/easemytrip-hotel-scraper').call(input, { maxTotalChargeUsd: 0.5 });

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const item of items) {
  console.log(item.name, item.pricePerNightWithTaxes, item.priceCurrency);
}
```

### Save as CSV or Excel

```bash
python to_csv.py <dataset ID> results.csv
python to_csv.py <dataset ID> results.xlsx
```

## What it costs

You pay per result plus a small start fee. ~1,000 properties ≈ $5.00 on the Free plan.

| Results | Free plan | Gold plan and above, about |
|---|---|---|
| 50 properties | $0.25 | $0.10 |
| 1,000 properties | $5.00 | $2.00 |
| 10,000 properties | $50.00 | $20.00 |

Prices as of December 2026; the [Store page](https://apify.com/knagymate/easemytrip-hotel-scraper) always shows the current ones. The examples stop at 50 properties, and the quick start scripts also set a $0.50 limit per run.

## Use cases

Paste one of these inputs into the Actor's JSON input in Apify Console, or use it as the input in the scripts above. The dates are examples, so set your own.

| Use case | What it does | Input | Store |
|---|---|---|---|
| Compare rates in one area | Hotels around Calangute in Goa for a weekend, with the distance of each one from the area. | [area-rates.json](examples/area-rates.json) | [Run it](https://apify.com/knagymate/easemytrip-hotel-scraper) |
| Find cheap, well-rated hotels | Jaipur, lowest prices first, up to 3,000 rupees a night and with a guest rating of 4.2 or more. | [cheapest-well-rated.json](examples/cheapest-well-rated.json) | [Run it](https://apify.com/knagymate/easemytrip-hotel-scraper) |
| Check discounts on upscale hotels | 4 and 5 star hotels in Udaipur with a guest rating of 4.2 or more, with the crossed-out price and the discount where there is one. | [upscale-discounts.json](examples/upscale-discounts.json) | [Run it](https://apify.com/knagymate/easemytrip-hotel-scraper) |
| Search around a landmark | Hotels near the Eiffel Tower between 100 and 300 US dollars a night, before taxes. | [landmark-usd.json](examples/landmark-usd.json) | [Run it](https://apify.com/knagymate/easemytrip-hotel-scraper) |
| Price a family stay | Five nights in Dubai for two adults and two children aged 4 and 9, in dirhams. | [family-stay.json](examples/family-stay.json) | [Run it](https://apify.com/knagymate/easemytrip-hotel-scraper) |
| Watch prices every day | No dates, so every run checks a one-night stay in Mumbai seven days ahead. Put it on a daily schedule to build a price history. | [daily-monitoring.json](examples/daily-monitoring.json) | [Run it](https://apify.com/knagymate/easemytrip-hotel-scraper) |

## FAQ

**What can I search for, and what are the limits?** One city, area or landmark per run. Area and landmark searches also fill `distanceKm`; it stays empty for cities. The Actor returns up to 100 properties by default, and `maxItems` changes that. It returns the guest rating and the number of reviews, not the review texts.

**Are taxes included?** `pricePerNight` is without taxes and fees, and so are `minPrice` and `maxPrice`. `pricePerNightWithTaxes` and `totalPrice` include them.

**Why are the results not strictly in price order?** EaseMyTrip sorts page by page, so a later page can start with a cheaper property than the last one before it. Sort by `pricePerNight` in your own code if you need a strict order.

**What does `freeCancellationUntil` mean?** Cancellation is free before this date. Some properties list a date that has already passed, so compare it with today's date and don't rely on `freeCancellation` alone.

**Which formats can I export?** JSON, CSV, Excel, XML, HTML and RSS from Apify Console or the API, or CSV and Excel with `to_csv.py`.

**How fresh is the data?** Every run reads the site when it starts, so the results show what was public at that moment. Schedule the Actor in Apify Console to keep a dataset current. The sample file is a fixed snapshot.

**Am I allowed to use the data?** The Actor returns publicly visible data. You are responsible for complying with the terms of EaseMyTrip and with the privacy laws that apply to you.

## Related Actors by the same author

- [Agoda Hotel Scraper](https://apify.com/knagymate/fast-agoda-scraper): hotel prices, discounts and availability on Agoda for any city and travel dates.
- [Traveloka Hotel Scraper](https://apify.com/knagymate/traveloka-scraper): hotel prices, discounts and availability on Traveloka for any destination and travel dates.
- [JTB Japan Hotel Scraper](https://apify.com/knagymate/jtb-scraper): hotel and ryokan prices in Japan from JTB, including flight and train packages.
- [Agoda Reviews Scraper](https://apify.com/knagymate/fast-agoda-reviews-scraper): guest reviews of Agoda hotels and apartments, with ratings, room type, length of stay and reviewer country.

## License

The example code is available under the [MIT license](LICENSE). The license does not cover the sample data in `sample/` or the Apify Actor itself. Sample data is included only to show the output format.
