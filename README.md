# Realtor.com Scraper

Scrape Realtor.com search results with SerpApi's Realtor.com Search API. Search homes for sale, rentals, and sold homes in a city, neighborhood, ZIP code, county, or state, with Realtor.com's filters for price or rent, beds, baths, home type, square feet, lot size, and pets, and its sort orders, e.g., newest, lowest price, recently reduced, or open house date. Get each home's Realtor.com property ID, address, link, status, home type, price, last price reduction, beds, baths, square feet, lot size, coordinates, next open house, brokerage or builder, and photos, with flags for new listings, new construction, pending and contingent sales, foreclosures, and virtual, video, and 3D tours. Rentals come with the pets they allow, and rental buildings with their name, property manager, and the ranges of their rents, beds, baths, and sizes. Each result links to the property's details with the Realtor.com Property API.

## How to scrape Realtor.com search results

Search Realtor.com with a simple GET request:

```text
https://serpapi.com/search?engine=realtor&q=78704&home_type=single_family&api_key=SERPAPI_API_KEY
```

- `q` is the location to search, like the search box of Realtor.com: a city, a neighborhood, a ZIP code, a county, or a state, e.g., `Austin, TX`, `Mission District, San Francisco, CA`, `78704`, `Travis County, TX`, or `California`.
- `api_key` is your SerpApi API key. Replace `SERPAPI_API_KEY` with it.
- `status_type` sets the listings to search: `sale` for homes for sale (default), `rent` for rentals, or `sold` for sold homes.
- `home_type` sets the types of homes, separated by commas, e.g., `single_family` or `townhomes,condos`. The options depend on `status_type`.
- `price`, `beds`, `baths`, `sqft`, and `lot_size` take a minimum, e.g., `beds=3` for 3 or more bedrooms, a range, e.g., `beds=2,3`, or a maximum after a comma, e.g., `price=,1000000`. `pets` sets the pets that rentals must allow: `cats`, `dogs`, or both.
- `sort_by` sorts the results, with options that depend on `status_type`, e.g., `newest`, `price_low`, `price_reduced`, or `open_house_date` for homes for sale.
- `page` gets the next pages of results, with up to 42 results per page.

Street addresses aren't supported: `q=372 Old Stone Rd, Austin, TX 78737` returns the error "Realtor.com couldn't find the location in the `q` parameter." To get a single home, use its property ID with the [Realtor.com Property API](https://serpapi.com/realtor-property-api?utm_source=github_realtor_scraper).

Single-family homes for sale in ZIP code 78704, in Austin, TX, had 124 results on 3 pages. The first was 2809 Kinney Oaks Ct at $775,000, with 3 beds, 2 baths, 1,654 square feet, a lot of 3,354 square feet, and an open house on 2026-12-19 from 12:00 to 14:00. On the first page, 9 of the 42 homes had a price reduction, e.g., $150,000 for 706 Barton Blvd, at $3,050,000, and 3 were new listings.

With `status_type=rent`, `price` is the monthly rent, and a rental building is a single result with the ranges of its units, e.g., The Oaks Apartments at 130 Cumberland Rd in 78704, with rents from $1,080 to $1,846 and units from studios to 2 bedrooms. With `status_type=sold`, `price` is the sold price, e.g., $5,495,000 for 1760 Chucunantah Rd, Miami, FL, but the `price` filter uses the last list price, like on Realtor.com: `price=500000,600000` for sold homes in Miami, FL, also returned 8746 SW 114th Pl, sold for $465,000. Sold homes in 78704 had no `price` in the responses.

[Register at SerpApi](https://serpapi.com?utm_source=github_realtor_scraper) to get your API key, and keep it private.

### Playground

Try the request live in the [SerpApi Playground](https://serpapi.com/playground?engine=realtor&q=78704&home_type=single_family&utm_source=github_realtor_scraper).

[![Realtor.com Search API results in the SerpApi Playground](images/playground.png)](https://serpapi.com/playground?engine=realtor&q=78704&home_type=single_family&utm_source=github_realtor_scraper)

## Code examples

The code examples read your API key from the `SERPAPI_API_KEY` environment variable:

```bash
export SERPAPI_API_KEY="SERPAPI_API_KEY"
```

Each example searches Realtor.com for single-family homes for sale in ZIP code 78704 and prints the address, price, beds, baths, and square feet of each home on the first page.

### curl integration

Send the request with curl, which prints the full JSON response:

```bash
curl --get https://serpapi.com/search \
 --data-urlencode engine="realtor" \
 --data-urlencode q="78704" \
 --data-urlencode home_type="single_family" \
 --data-urlencode api_key="$SERPAPI_API_KEY"
```

### JavaScript integration

Install the [SerpApi JavaScript library](https://github.com/serpapi/serpapi-javascript) and set your project to use ES modules:

```bash
npm install serpapi
npm pkg set type=module
```

Create an `index.js` file:

```javascript
import { getJson } from "serpapi";

const results = await getJson({
  engine: "realtor",
  api_key: process.env.SERPAPI_API_KEY,
  q: "78704",
  home_type: "single_family",
});

for (const home of results.organic_results ?? []) {
  console.log(home.title, home.price ?? "", home.beds ?? "", home.baths ?? "", home.square_feet ?? "");
}
```

Run it with `node index.js`.

### Python integration

Install the [SerpApi Python library](https://github.com/serpapi/serpapi-python):

```bash
pip install serpapi
```

Create a `main.py` file:

```python
import os
import serpapi

client = serpapi.Client(api_key=os.getenv("SERPAPI_API_KEY"))
results = client.search({
    "engine": "realtor",
    "q": "78704",
    "home_type": "single_family",
})

for home in results.get("organic_results", []):
    print(home["title"], home.get("price"), home.get("beds"), home.get("baths"), home.get("square_feet"))
```

Run it with `python main.py`.

### Ruby integration

Install the [SerpApi Ruby library](https://github.com/serpapi/serpapi-ruby):

```bash
gem install serpapi
```

Create a `main.rb` file:

```ruby
require "serpapi"

client = SerpApi::Client.new(engine: "realtor", api_key: ENV.fetch("SERPAPI_API_KEY"))
results = client.search(q: "78704", home_type: "single_family")

results.fetch(:organic_results, []).each do |home|
  puts "#{home[:title]} #{home[:price]} #{home[:beds]} #{home[:baths]} #{home[:square_feet]}"
end

client.close
```

Run it with `ruby main.rb`.

### PHP integration

Install the [SerpApi PHP library](https://github.com/serpapi/serpapi-php):

```bash
composer require serpapi/serpapi-php
```

Create an `index.php` file:

```php
<?php
require 'vendor/autoload.php';

use SerpApi\Client;

$client = new Client(getenv('SERPAPI_API_KEY'), 'realtor');
$results = $client->search([
  'q' => '78704',
  'home_type' => 'single_family',
]);

foreach ($results->organic_results ?? [] as $home) {
  echo implode(' ', [$home->title, $home->price ?? '', $home->beds ?? '', $home->baths ?? '', $home->square_feet ?? '']) . PHP_EOL;
}
```

Run it with `php index.php`.

### Go integration

Create a Go module and install the [SerpApi Go library](https://github.com/serpapi/serpapi-golang):

```bash
go mod init example.com/realtor
go get github.com/serpapi/serpapi-golang
```

Create a `main.go` file:

```go
package main

import (
	"fmt"
	"os"

	"github.com/serpapi/serpapi-golang"
)

func main() {
	setting := serpapi.NewSerpApiClientSetting(os.Getenv("SERPAPI_API_KEY"))
	setting.Engine = "realtor"
	client := serpapi.NewClient(setting)

	results, err := client.Search(map[string]string{
		"q":         "78704",
		"home_type": "single_family",
	})
	if err != nil {
		panic(err)
	}

	homes, _ := results["organic_results"].([]interface{})
	for _, item := range homes {
		home := item.(map[string]interface{})
		price, _ := home["price"].(string)
		fmt.Println(home["title"], price, home["beds"], home["baths"], home["square_feet"])
	}
}
```

Run it with `go run .`.

### Rust integration

Create a Cargo project and add the [SerpApi Rust library](https://github.com/serpapi/serpapi-rust) and Tokio:

```bash
cargo new realtor && cd realtor
cargo add serpapi tokio --features tokio/full
```

Replace `src/main.rs` with:

```rust
use serpapi::serpapi::Client;
use std::collections::HashMap;
use std::env;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut default = HashMap::new();
    default.insert("api_key".to_string(), env::var("SERPAPI_API_KEY")?);
    default.insert("engine".to_string(), "realtor".to_string());
    let client = Client::new(default)?;

    let mut parameter = HashMap::new();
    parameter.insert("q".to_string(), "78704".to_string());
    parameter.insert("home_type".to_string(), "single_family".to_string());

    let results = client.search(parameter).await?;
    if let Some(homes) = results["organic_results"].as_array() {
        for home in homes {
            println!(
                "{} {} {} {} {}",
                home["title"].as_str().unwrap_or_default(),
                home["price"].as_str().unwrap_or_default(),
                home["beds"],
                home["baths"],
                home["square_feet"]
            );
        }
    }
    Ok(())
}
```

Run it with `cargo run`.

### Other programming languages

Official libraries are also available for [Java](https://github.com/serpapi/serpapi-java), [.NET](https://github.com/serpapi/serpapi-dotnet), [Swift](https://github.com/serpapi/serpapi-swift), and [C++](https://github.com/serpapi/serpapi-cpp). See [SerpApi integrations](https://serpapi.com/integrations?utm_source=github_realtor_scraper) for setup guides, or use a simple GET request from any programming language.

### Errors

Failed requests return an HTTP error status and a JSON body with an `error` message. The most common are `401` for an invalid API key, `400` for a missing or invalid parameter, such as a missing `q`, and `429` when you exceed your hourly throughput limit or run out of searches. Invalid values also return `400`, e.g., "Unsupported `sold_date` sort_by parameter for `sale` status_type.", "Unsupported values for `home_type` parameter: apartment" for `home_type=apartment` with homes for sale, "`sqft` parameter can't be used when `status_type` is `rent`.", "`pets` parameter can only be used when `status_type` is `rent`.", "`price` parameter must be a number, or two comma-separated numbers defining a min/max range.", or "`page` parameter must be an integer between 1 and 238." See [API status and error codes](https://serpapi.com/api-status-and-error-codes?utm_source=github_realtor_scraper) for the full list.

A search without results still returns `200`, with `search_metadata.status` set to `Success`, `search_information.organic_results_state` set to `Fully empty`, and an `error` message, so check for `error` before reading `organic_results`. A location that Realtor.com can't find, e.g., `qwxzvbnmplk` or a street address, returns "Realtor.com couldn't find the location in the `q` parameter." Filters that no home matches, e.g., `home_type=farm` in 78704, and a page after the last, e.g., page 4 of single-family homes for sale in 78704, whose 124 results end on page 3, return "Realtor.com hasn't returned any results for this query."

## Output formats: JSON and Markdown

Choose structured JSON for applications or Markdown for LLMs and AI agents:

- JSON is the default output and is useful when you need individual result fields.
- Add `output=md` to receive Markdown instead, which is more token-efficient.

Markdown is plain text, not JSON: YAML front matter with the search metadata and parameters, followed by the total results, a table of the homes with a column for each field, with the title linked to Realtor.com, the lot area with its unit, e.g., "3354 sqft", the open house as its start and end, the flags as badges, e.g., "Virtual tour", "New listing", or "Rent special", the coordinates as latitude and longitude, e.g., "30.243593, -97.774234", and the thumbnail as an image, and links to the other pages in Markdown. Rental buildings have each range in one column, e.g., "$1,080 - $1,846" for the rent and "0 - 2" for the beds. The `serpapi_link` of each result, its second photo, the `extracted_` numbers, and the separate address fields are only in the JSON response. Read the response body as text instead of parsing it.

| Client | Markdown request |
|--------|------------------|
| curl | `--data-urlencode output="md"` |
| Python | `client.search({..., "output": "md"})` |
| PHP | `$client->md([...])` |
| Go | `client.Md(map[string]string{...})` |
| Rust | `client.md(parameter).await?` |

If your SDK doesn't have a Markdown helper yet, send a plain HTTP request with `output=md` and read the body as text. Learn more about [Markdown output](https://serpapi.com/markdown-output?utm_source=github_realtor_scraper).

## Realtor.com Search API parameters

See the [Realtor.com Search API documentation](https://serpapi.com/realtor-search-api?utm_source=github_realtor_scraper) and its pages on [filtering](https://serpapi.com/realtor-filtering?utm_source=github_realtor_scraper) and [sorting](https://serpapi.com/realtor-sorting?utm_source=github_realtor_scraper) for more details.

| Name | Description | Requirement |
|------|-------------|-------------|
| **Search query** | | |
| `q` | The location to search, like the search box of Realtor.com: a city, a neighborhood, a ZIP code, a county, or a state (e.g., `Austin, TX`, `Mission District, San Francisco, CA`, `78704`, `Travis County, TX`, or `California`). Street addresses aren't supported: like locations that Realtor.com can't find (e.g., `qwxzvbnmplk`), they return an error without results. Use the Realtor.com Property API to get a single home. | Required |
| **Advanced filters** | | |
| `status_type` | The listings to search: `sale` for homes for sale (default), `rent` for rentals, or `sold` for sold homes. Other values (e.g., `pending`) return a `400` error. | Optional |
| `price` | The price range in US dollars: a minimum (e.g., `500000`), a range (e.g., `500000,1500000`), or a maximum after a comma (e.g., `,1500000`). With `rent`, it's the monthly rent (e.g., `,2000`). Sold homes are filtered by their last list price, like on Realtor.com, so their sold price can be outside the range (e.g., $465,000 for `500000,600000` in Miami, FL). A minimum greater than the maximum returns a `400` error. | Optional |
| `beds` | The number of bedrooms: a minimum (e.g., `3` for 3 or more), a range (e.g., `2,3`), or a maximum after a comma (e.g., `,3`). Studios have 0 bedrooms, so `0,0` gets studios. Rental buildings match by the range of their units, e.g., Magnolia Flats, with studios to 2 bedrooms, for `beds=2` in Austin, TX. | Optional |
| `baths` | The number of bathrooms, with half bathrooms as 0.5: a minimum (e.g., `1.5`), a range (e.g., `1,2`), or a maximum after a comma (e.g., `,2`). | Optional |
| `home_type` | The types of homes, separated by commas (e.g., `townhomes,condos`). Without it, you get all types. With `sale` or `sold`: `single_family`, `condos`, `townhomes`, `multi_family`, `mobile`, `land`, `farm`, `coop`, or `condop`. With `rent`: `apartment`, `single_family`, `condos`, or `townhomes`. Other values (e.g., `apartment` with `sale`) return a `400` error. | Optional |
| `sqft` | The living area in square feet: a minimum (e.g., `1000`), a range (e.g., `1500,3000`), or a maximum after a comma (e.g., `,2000`). Not available with `rent`, where it returns a `400` error. | Optional |
| `lot_size` | The lot size in square feet: a minimum (e.g., `10000`), a range (e.g., `3000,5000`), or a maximum after a comma (e.g., `,5000`). Not available with `rent`, where it returns a `400` error. | Optional |
| `pets` | The pets that rentals must allow: `cats`, `dogs`, or both (`cats,dogs`). Only available with `rent`: other status types return a `400` error. | Optional |
| **Sorting** | | |
| `sort_by` | The sort order. The options depend on `status_type`, and the first of each list is the default. With `sale`: `relevant`, `newest` (new listings first), `price_low`, `price_high`, `year_built`, `open_house_date` (homes with an open house first, the earliest first), `price_reduced` (homes with a price reduction first), `sqft` (the largest first), `lot_size` (the largest first), or `photo_count`. With `sold`: `sold_date`, `price_low`, `price_high`, `sqft`, `lot_size`, or `photo_count`. With `rent`: `relevant` (Best match), `newest` (Recently added), `price_high`, or `price_low`. An option of another status type (e.g., `sold_date` with `sale`) returns a `400` error. | Optional |
| **Pagination** | | |
| `page` | The page number (e.g., `1` (default) for the first page, `2` for the second). Each page has up to 42 results, and Realtor.com returns up to 238 pages. Other numbers (e.g., `0` or `239`) return a `400` error, and a page after the last returns an error without results. | Optional |
| **SerpApi parameters** | | |
| `engine` | Set to `realtor`. | Required |
| `api_key` | Your private SerpApi API key. | Required |
| `no_cache` | Set to `true` to request fresh results instead of using the one-hour cache. Can't be combined with `async`. | Optional |
| `async` | Set to `true` for later retrieval through the [Searches Archive API](https://serpapi.com/search-archive-api?utm_source=github_realtor_scraper). Can't be combined with `no_cache` or used with Ludicrous Speed enabled. | Optional |
| `zero_trace` | Enterprise only. Set to `true` to skip storing search parameters, files, and metadata on SerpApi servers. | Optional |
| `output` | Set to `json` (default), `html` for an HTML page that SerpApi renders from the results, since Realtor.com returns JSON, or `md` for Markdown. | Optional |
| `json_restrictor` | Limit the JSON response to the fields you need. See the [JSON Restrictor](https://serpapi.com/json-restrictor?utm_source=github_realtor_scraper) documentation. | Optional |

## Available data on Realtor.com search results (JSON response)

Each item in `organic_results` is a home, a rental building, or a builder's plan from the Realtor.com search results, with its prices in US dollars, and `search_information` has the number of results of the search. The field guides below describe the possible fields and their types; they aren't literal API responses.

### What you get depends on the listing

Some fields appear only for some listings:

| Listing | Fields |
|---------|--------|
| A home for sale | `broker_name`, e.g., Compass RE Texas, `price_reduction` after a price cut, e.g., $66,000 for 4020 Valley View Rd Unit B, Austin, TX, at $584,000, and `open_house` with the next open house, e.g., 2026-12-19 from 12:00 to 14:00 for 2809 Kinney Oaks Ct. Only homes for sale had `price_reduction` and `open_house` in the responses |
| A rental building | `building_name`, e.g., The Oaks Apartments, `property_manager_name`, e.g., Martine Property Management, `pets_allowed`, e.g., cats and dogs, and the ranges of its units in `price` and `max_price`, e.g., $1,080 and $1,846, `beds` and `max_beds`, `baths` and `max_baths`, and `square_feet` and `max_square_feet`, plus the `has_new_units` and `has_rent_special` flags. No `broker_name` or `lot_area` |
| A single rental | `price` with the monthly rent, e.g., $2,400 for 1704 Waterloo Trl Unit B, Austin, TX, with 2 beds, and, for some, `pets_allowed`. No `broker_name` or `lot_area` |
| A sold home | `price` with the sold price, e.g., $5,495,000 for 1760 Chucunantah Rd, Miami, FL, but no sold date: the Realtor.com Property API has it in `last_sold_date`, e.g., 2026-12-17 for 36 NW 6th Ave Ph 9, Miami, FL, sold for $290,000. The sold homes in 78704 had no `price`, and most had no `images` |
| A builder's plan, to be built | `status` set to `ready_to_build`, the plan and its community instead of the street in `title` and `address.street`, e.g., Paramount Plan, Revelry Community, Del Valle, TX 78617, at $324,990, and `builder_name`, e.g., DRB Homes, but no `broker_name` or `lot_area`. Its link ends with `P` and the property ID, e.g., `_P417000989441` |
| A new construction listed by its builder | `is_new_construction` and `builder_name` instead of `broker_name`, e.g., D.R. Horton for 14713 Inch Worm Rd, Del Valle, TX 78617, at $411,340 |
| Land | `lot_area`, usually without `beds`, `baths`, or `square_feet`, e.g., a lot of 15,912 square feet at $99,000 for 7005 Geneva Dr, Austin, TX 78723 |
| A home without a street address | Only the city, state, and ZIP code in `title` and `address`, e.g., Austin, TX 78704 for a home at $1,799,000 on page 2 of single-family homes for sale in 78704 |

`property_id` is Realtor.com's ID of the property, e.g., 8455749965 for 2809 Kinney Oaks Ct, and `link` links to it on Realtor.com, e.g., `https://www.realtor.com/realestateandhomes-detail/2809-Kinney-Oaks-Ct_Austin_TX_78704_M84557-49965`, or to a `/rentals/details/` page for rentals. A property for sale and for rent has the same `property_id` in both searches, e.g., 803 Herndon Ln, Austin, TX, at $1,995,000 and at $10,500 a month. Each result's `serpapi_link` gets the property's details with the [Realtor.com Property API](https://serpapi.com/realtor-property-api?utm_source=github_realtor_scraper), e.g., `https://serpapi.com/search.json?engine=realtor_property&property_id=8455749965`, which for 2809 Kinney Oaks Ct returned 40 photos, 2 open houses, on 2026-12-19 and 2026-12-20, its price, tax, and permit history, 10 schools, its environmental risk, an estimated monthly payment, and home value estimates. Prices are strings with the dollar sign and commas, e.g., $775,000, and integers in the `extracted_` fields, e.g., 775000. `search_metadata.realtor_url` links to the same search on Realtor.com, e.g., `https://www.realtor.com/realestateandhomes-search/78704/type-single-family-home`.

Each page has up to 42 results. To get the next page, increase `page` or follow `serpapi_pagination.next`. `serpapi_pagination.other_pages` links to up to 10 nearby pages, e.g., pages 2 to 11 from page 1 of `New York`. Realtor.com returns up to 238 pages: `New York` had 70,279 results, and page 238 had 42 results, no `next`, and links to pages 228 to 237. A search with a single page, e.g., the 40 homes for sale in `Mission District, San Francisco, CA`, has only `current` in `serpapi_pagination`.

### Organic results

Each result in `organic_results` can include these fields:

```json
{
  "organic_results": [
    {
      "property_id": "String - Realtor.com ID of the property, e.g., 8455749965",
      "title": "String - Full address of the home, e.g., 2809 Kinney Oaks Ct, Austin, TX 78704, or the plan and its community for a builder's plan, e.g., Paramount Plan, Revelry Community, Del Valle, TX 78617",
      "link": "String - Link to the home on Realtor.com",
      "serpapi_link": "String - SerpApi link to the details of the property with the Realtor.com Property API",
      "status": "String - for_sale, for_rent, sold, or ready_to_build",
      "home_type": "String - Type of the home, e.g., single_family, condos, townhomes, multi_family, coop, land, farm, mobile, apartment, or duplex_triplex",
      "is_pending": "Boolean - true for a pending sale or rental",
      "is_contingent": "Boolean - true for a contingent sale or rental",
      "is_foreclosure": "Boolean - true for a foreclosure",
      "is_new_listing": "Boolean - true for a new listing",
      "is_new_construction": "Boolean - true for a new construction",
      "has_new_units": "Boolean - true for a rental building with new units available",
      "has_rent_special": "Boolean - true for a rental building with a rent special",
      "price": "String - Price, as displayed: the asking price, e.g., $775,000, the sold price of a sold home, or the monthly rent of a rental, from the cheapest unit of a building, e.g., $1,080",
      "extracted_price": "Integer - Price as a number, e.g., 775000",
      "max_price": "String - Monthly rent of the most expensive unit of a building, as displayed, e.g., $1,846",
      "extracted_max_price": "Integer - Monthly rent of the most expensive unit as a number, e.g., 1846",
      "price_reduction": "String - Amount of the last price reduction, as displayed, e.g., $66,000",
      "extracted_price_reduction": "Integer - Amount of the last price reduction as a number, e.g., 66000",
      "beds": "Integer - Number of bedrooms, 0 for a studio, or the fewest of the units of a building, e.g., 3",
      "max_beds": "Integer - Most bedrooms of the units of a building, e.g., 2",
      "baths": "Float - Number of bathrooms, with half bathrooms as 0.5, or the fewest of the units of a building, e.g., 2.0",
      "max_baths": "Float - Most bathrooms of the units of a building, e.g., 1.5",
      "square_feet": "Integer - Living area in square feet, or that of the smallest unit of a building, e.g., 1654",
      "max_square_feet": "Integer - Living area of the largest unit of a building in square feet, e.g., 960",
      "lot_area": {
        "value": "Integer - Lot size, e.g., 3354",
        "unit": "String - Unit of the lot size, e.g., sqft"
      },
      "pets_allowed": "Array[String] - Pets allowed in a rental: cats, dogs, or both",
      "building_name": "String - Name of a rental building, e.g., The Oaks Apartments",
      "address": {
        "street": "String - Street address, with the unit, e.g., 2809 Kinney Oaks Ct, or the plan and its community for a builder's plan",
        "city": "String - City, e.g., Austin",
        "state": "String - Two-letter state code, e.g., TX",
        "zipcode": "String - ZIP code, e.g., 78704"
      },
      "gps_coordinates": {
        "latitude": "Float - Latitude, e.g., 30.243593",
        "longitude": "Float - Longitude, e.g., -97.774234"
      },
      "open_house": {
        "start_date": "String - Start of the next open house, in the local time of the home, e.g., 2026-12-19T12:00:00",
        "end_date": "String - End of the next open house, e.g., 2026-12-19T14:00:00"
      },
      "broker_name": "String - Name of the brokerage or broker of the listing, e.g., Compass RE Texas",
      "builder_name": "String - Name of the builder of a new construction or a builder's plan, e.g., D.R. Horton or DRB Homes",
      "property_manager_name": "String - Name of the property manager of a rental building, e.g., Martine Property Management",
      "thumbnail": "String - Link to the main photo",
      "images": "Array[String] - Links to 2 photos, the first being the thumbnail",
      "has_3d_model": "Boolean - true for a listing with a 3D tour",
      "has_virtual_tour": "Boolean - true for a listing with a virtual tour",
      "has_video": "Boolean - true for a listing with a video tour"
    }
  ]
}
```

Every result in the responses had `property_id`, `title`, `link`, `serpapi_link`, `status`, `home_type`, and `address`. The `is_` and `has_` flags appear only when they're `true`, and `is_pending` and `is_contingent` appeared on some rentals too. `lot_area.unit` was always sqft. Some buildings had only some of the `max_` fields, e.g., Springdale Estates Townhomes in Austin, TX, with 2 to 3 beds at $1,350, without `max_price`. Some results had no `gps_coordinates`, e.g., Willard St, Centereach, NY 11720, some had no `images`, and some sold homes had no `thumbnail` either. `home_type` also had values that aren't options of the `home_type` parameter: duplex_triplex for rentals, even with `home_type=townhomes,condos`, condo for builders' plans, apartment for 720 York St Unit 212, San Francisco, CA, for sale, and condo_townhome_rowhome_coop for a sold home in Miami, FL.

### Search information and pagination

`search_information` has the number of results, and `serpapi_pagination` links to the other pages:

```json
{
  "search_information": {
    "total_results": "Integer - Number of results of the search, e.g., 124",
    "organic_results_state": "String - Fully empty for a search without results"
  },
  "serpapi_pagination": {
    "current": "Integer - Current page",
    "previous": "String - SerpApi link to the previous page",
    "next": "String - SerpApi link to the next page",
    "other_pages": {
      "2": "String - SerpApi link to page 2"
    }
  }
}
```

`organic_results_state` appears only in responses without results, which have no `organic_results` or `serpapi_pagination`. A location that Realtor.com can't find has no `total_results`, a search that no home matches has `total_results` set to 0, and a page after the last has the `total_results` of the search, e.g., 124 for page 4 of single-family homes for sale in 78704.

## AI agents and no-code

### MCP

Give AI agents and assistants a Realtor.com search tool with the hosted [SerpApi MCP server](https://github.com/serpapi/serpapi-mcp) at `https://mcp.serpapi.com/mcp`.

Claude Code:

```bash
claude mcp add --transport http serpapi https://mcp.serpapi.com/mcp --header "Authorization: Bearer $SERPAPI_API_KEY"
```

Codex, which reads the key from `SERPAPI_API_KEY`:

```bash
codex mcp add serpapi --url https://mcp.serpapi.com/mcp --bearer-token-env-var SERPAPI_API_KEY
```

Other MCP clients:

```json
{
  "mcpServers": {
    "serpapi": {
      "type": "http",
      "url": "https://mcp.serpapi.com/SERPAPI_API_KEY/mcp"
    }
  }
}
```

The server's engine catalog includes the `realtor` engine, and its `serpapi://engines/realtor` resource describes the parameters. Ask your agent to search Realtor.com with the `realtor` engine, e.g., for single-family homes for sale in ZIP code 78704. The resulting tool call looks like this:

```json
{
  "name": "search",
  "arguments": {
    "params": {
      "engine": "realtor",
      "q": "78704",
      "home_type": "single_family"
    }
  }
}
```

See the [MCP integration guide](https://serpapi.com/integrations/mcp?utm_source=github_realtor_scraper) for more clients and self-hosting.

### CLI

Search Realtor.com from your terminal or from AI agent workflows with the [SerpApi CLI](https://github.com/serpapi/serpapi-cli):

```bash
brew tap serpapi/homebrew-tap
brew install serpapi-cli
```

The CLI picks up `SERPAPI_API_KEY` from your environment. You can also run `serpapi login` to save a key.

```bash
serpapi search engine=realtor q=78704 home_type=single_family
serpapi search engine=realtor q=78704 home_type=single_family sort_by=price_reduced --fields "organic_results[].{title, price, price_reduction, square_feet}"
serpapi search engine=realtor q=78704 home_type=single_family output=md
```

### No-code tools

Use SerpApi APIs without writing code:

- [NoCodeSerpApi](https://nocodeserpapi.com/)
- [SerpApi with n8n](https://serpapi.com/blog/tag/n8n/)
- [SerpApi with Make](https://serpapi.com/blog/tag/make/)
- [More integrations](https://github.com/serpapi/serpapi-integrations/)

## Use cases

- Compare asking prices and prices per square foot by ZIP code or neighborhood, e.g., the 124 single-family homes for sale in 78704 had a median price of $1,077,500 and a median of about $639 per square foot, from $465,000 for 1600 Grayford Dr to $5,950,000 for 1407 Newning Ave.
- Track new listings and price cuts in an area with `sort_by=newest` and `sort_by=price_reduced`, which list them first, e.g., 4 new listings and 18 price reductions among the 124 homes in 78704, up to $150,000 for 706 Barton Blvd, at $3,050,000.
- Compare rents across buildings and single rentals, e.g., The Oaks Apartments in 78704, with rents from $1,080 to $1,846 for studios to 2 bedrooms, and 1704 Waterloo Trl Unit B, a 2-bedroom single-family rental at $2,400 a month.
- Check sold homes as comparables, e.g., the 42 sold single-family homes with 3 or more bedrooms on the first page of ZIP code 33133 in Miami, FL, had a median sold price of $3,100,000, and the 40 of them with square feet a median of about $1,043 per square foot, such as 1760 Chucunantah Rd, sold for $5,495,000 with 6 beds and 3,962 square feet.
- Plan open house visits with `sort_by=open_house_date`, e.g., 9 single-family homes in 78704 had open houses, starting with 2404 Arpdale St on 2026-12-19 from 10:00 to 12:00.
- Measure supply in a market with `total_results`, e.g., 124 single-family homes for sale, 57 single-family rentals, and 362 rentals of all types in 78704.
- Shortlist homes from search results, then follow each `serpapi_link` to the Realtor.com Property API for their price history, taxes, schools, and environmental risk.
- Give AI agents and home-search assistants a tool to find homes with filters, e.g., for "2- or 3-bedroom houses in 78704 under $1,000,000", `beds=2,3` and `price=,1000000` returned 53 results.

## Related scrapers

- [Realtor.com Property Scraper](https://github.com/serpapi/realtor-property-scraper): details, history, and surroundings of each result's property
- [Airbnb Scraper](https://github.com/serpapi/airbnb-scraper): places to stay and their prices from Airbnb search results
- [Google Maps Scraper](https://github.com/serpapi/google-maps-scraper): places near a home on Google Maps
- [Facebook Marketplace Scraper](https://github.com/serpapi/facebook-marketplace-scraper): Facebook Marketplace listings, including property rentals

## Contact

Feel free to reach out at [contact@serpapi.com](mailto:contact@serpapi.com).
