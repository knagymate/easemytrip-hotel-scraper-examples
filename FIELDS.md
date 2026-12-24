# Output fields of the EaseMyTrip Hotel Scraper

Every property is one row with these fields. Long examples are shortened.

| Field | Type | Description | Example |
|---|---|---|---|
| `propertyId` | string | EaseMyTrip property ID | `4123977` |
| `emtHotelId` | string | EaseMyTrip hotel code (`EMTHOTEL-…`), also part of the hotel page link | `EMTHOTEL-1242211` |
| `name` | string | Property name | `Dimar Beach Hotel` |
| `url` | string | Link to the property page on EaseMyTrip | `https://www.easemytrip.com/hotels/dimar-beach-hotel-1242211/` |
| `bookingUrl` | string | Link to the property's room selection for your dates and guests | `https://www.easemytrip.com/hotel-new/details?e=2412202603341…` |
| `propertyType` | string | Property category, e.g. `Hotels`, `Resorts`, `Villas`, `Homestays` | `Hotels` |
| `chain` | string | Hotel chain or brand; empty or `independent` for properties without one | `independent` |
| `image` | string | Main photo URL | `https://img.easemytrip.com/emthotel-1242211/8/m/l/2671497_0.…` |
| `images` | array | All photo URLs returned in the search results | `https://img.easemytrip.com/emthotel-1242211/8/m/l/2671497_0.…` |
| `address` | object | `street`, `area` and `city` of the property |  |
| `location` | object | `latitude` and `longitude` |  |
| `distanceKm` | number | Distance from the searched area or landmark in km; `null` for city searches | `0.06` |
| `distanceText` | string | The distance as EaseMyTrip shows it, e.g. `0.87 km from Calangute` | `0.06 km from Calangute` |
| `starRating` | number | Hotel star class, `null` if unrated | `2.5` |
| `reviewScore` | number | Guest rating on a 0–5 scale, `null` if the property has no rating yet | `5` |
| `reviewCount` | integer | Number of guest reviews, `null` if none | `1` |
| `amenities` | array | Main amenities, e.g. `wifi`, `parking`, `gym` | `wifi` |
| `highlights` | array | Highlights shown on the listing, e.g. `Beach Front`, `Early Check-In (Subject to availability)` | `Couple Friendly` |
| `roomType` | string | The cheapest room offered for your search | `Standard Room` |
| `inclusions` | array | What the room rate includes (meal plan, Wi-Fi, extras) | `Express check-in` |
| `breakfastIncluded` | boolean | `true` / `false` when the meal plan says so, `null` if it doesn't mention breakfast | `false` |
| `pricePerNight` | number | Nightly price for all rooms after discounts, **taxes and fees excluded**; `null` if sold out | `1668` |
| `taxesPerNight` | number | Taxes and fees per night for all rooms | `92` |
| `pricePerNightWithTaxes` | number | `pricePerNight` + `taxesPerNight` | `1760` |
| `totalPrice` | number | Price of the whole stay with taxes and fees (`pricePerNightWithTaxes` × nights) | `3520` |
| `originalPricePerNight` | number | Crossed-out nightly price before discounts, `null` if there is no discount | `1813` |
| `discountPercent` | number | Discount from `originalPricePerNight` to `pricePerNight`, in % | `8` |
| `couponCode` | string | EaseMyTrip coupon already applied to the price, if any | `EMTHOTELS` |
| `priceCurrency` | string | Currency of all prices | `INR` |
| `freeCancellation` | boolean | `true` if the rate can be cancelled for free before `freeCancellationUntil` | `false` |
| `freeCancellationUntil` | string | Free cancellation is possible before this date, `YYYY-MM-DD`; it can be a date that has already passed | `2027-02-17` |
| `cancellationPolicy` | string | The full cancellation policy text | `NonRefundable Booking` |
| `payAtHotel` | boolean | `true` if you can pay at the property | `false` |
| `isLowestPriceGuarantee` | boolean | `true` if the property is covered by EaseMyTrip's Lowest Price Guarantee | `false` |
| `isLastMinuteDeal` | boolean | `true` if the price is a last-minute deal | `false` |
| `isSoldOut` | boolean | `true` if the property has no rooms left for your dates | `false` |
| `destination` | string | The destination that was searched, as resolved from `search` | `Calangute, Goa, Goa, India` |
| `checkIn` | string | Check-in date of the search, `YYYY-MM-DD` | `2027-02-19` |
| `checkOut` | string | Check-out date of the search, `YYYY-MM-DD` | `2027-02-21` |
| `nights` | integer | Number of nights | `2` |
| `rooms` | integer | Number of rooms searched | `1` |
| `adults` | integer | Number of adults searched | `2` |
| `children` | integer | Number of children searched | `0` |
| `scrapedAt` | string | Time of scraping, ISO 8601 UTC | `2026-12-23T22:04:13Z` |
